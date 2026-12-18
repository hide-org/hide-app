# Tasks Integration Design

## Overview
This document outlines how to integrate the Tasks feature into the existing Hide app architecture. Tasks will be background processes that can run independently of the UI while maintaining the current chat-based interaction model.

## Current Architecture Components

1. **Main Process**
   - `llm.ts`: Handles LLM interactions and tool execution
   - `db.ts`: Manages SQLite database operations
   - Global API definitions in `global.d.ts`

2. **UI Components**
   - `Chat.tsx`: Main chat container managing state
   - `ChatArea.tsx`: Chat interface and message handling

## Task Integration

### 1. Database Schema Extensions

```sql
-- New tables for tasks
CREATE TABLE tasks (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    status TEXT NOT NULL,
    type TEXT NOT NULL,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    created_by TEXT NOT NULL,
    project_id TEXT,
    conversation_id TEXT,
    metadata TEXT,
    FOREIGN KEY (project_id) REFERENCES projects(id),
    FOREIGN KEY (conversation_id) REFERENCES conversations(id)
);

-- Task events for tracking progress
CREATE TABLE task_events (
    id TEXT PRIMARY KEY,
    task_id TEXT NOT NULL,
    type TEXT NOT NULL,
    data TEXT,
    created_at INTEGER NOT NULL,
    FOREIGN KEY (task_id) REFERENCES tasks(id)
);
```

### 2. Types Extension (`types.ts`)

```typescript
export interface Task {
    id: string;
    title: string;
    status: TaskStatus;
    type: TaskType;
    createdAt: number;
    updatedAt: number;
    createdBy: string;
    projectId?: string;
    conversationId?: string;
    metadata: Record<string, any>;
}

export enum TaskStatus {
    PENDING = 'pending',
    RUNNING = 'running',
    WAITING_FOR_INPUT = 'waiting_for_input',
    COMPLETED = 'completed',
    FAILED = 'failed',
    CANCELLED = 'cancelled'
}

export enum TaskType {
    GITHUB_PR = 'github_pr',
    CUSTOM = 'custom'
}

export interface TaskEvent {
    id: string;
    taskId: string;
    type: TaskEventType;
    data?: any;
    createdAt: number;
}

export enum TaskEventType {
    CREATED = 'created',
    STATUS_CHANGED = 'status_changed',
    TOOL_EXECUTED = 'tool_executed',
    MESSAGE_SENT = 'message_sent',
    ERROR = 'error',
    COMPLETED = 'completed'
}
```

### 3. Main Process Extensions

#### 3.1. Task Manager (`main/task-manager.ts`)
```typescript
export class TaskManager {
    private tasks: Map<string, Task>;
    private runners: Map<string, TaskRunner>;

    constructor() {
        this.tasks = new Map();
        this.runners = new Map();
    }

    async createTask(params: CreateTaskParams): Promise<Task> {
        const task = {
            id: uuidv4(),
            ...params,
            status: TaskStatus.PENDING,
            createdAt: Date.now(),
            updatedAt: Date.now()
        };

        await db.createTask(task);
        this.tasks.set(task.id, task);
        
        const runner = new TaskRunner(task);
        this.runners.set(task.id, runner);
        
        return task;
    }

    async startTask(taskId: string): Promise<void> {
        const runner = this.runners.get(taskId);
        if (!runner) throw new Error('Task not found');
        await runner.start();
    }

    async handleUserInput(taskId: string, input: string): Promise<void> {
        const runner = this.runners.get(taskId);
        if (!runner) throw new Error('Task not found');
        await runner.handleInput(input);
    }
}
```

#### 3.2. Task Runner (`main/task-runner.ts`)
```typescript
export class TaskRunner {
    private task: Task;
    private llmService: LLMService;
    private conversation: Conversation;

    constructor(task: Task) {
        this.task = task;
        this.llmService = new LLMService();
    }

    async start() {
        try {
            await this.updateStatus(TaskStatus.RUNNING);
            await this.initializeConversation();
            await this.runTaskLoop();
        } catch (error) {
            await this.handleError(error);
        }
    }

    private async runTaskLoop() {
        // Main task execution loop
        // Continues running even when chat is closed
        while (this.task.status === TaskStatus.RUNNING) {
            try {
                const result = await this.executeNextStep();
                if (result.needsUserInput) {
                    await this.updateStatus(TaskStatus.WAITING_FOR_INPUT);
                    break;
                }
            } catch (error) {
                await this.handleError(error);
                break;
            }
        }
    }

    async handleInput(input: string) {
        if (this.task.status !== TaskStatus.WAITING_FOR_INPUT) {
            throw new Error('Task is not waiting for input');
        }

        await this.addMessage({ role: 'user', content: input });
        await this.updateStatus(TaskStatus.RUNNING);
        await this.runTaskLoop();
    }
}
```

### 4. API Extensions (`global.d.ts`)

```typescript
declare global {
    interface Window {
        // ... existing declarations ...
        tasks: {
            getAll: () => Promise<Task[]>;
            get: (id: string) => Promise<Task>;
            create: (params: CreateTaskParams) => Promise<Task>;
            start: (id: string) => Promise<void>;
            cancel: (id: string) => Promise<void>;
            sendInput: (id: string, input: string) => Promise<void>;
            getEvents: (id: string) => Promise<TaskEvent[]>;
        };
    }
}
```

### 5. UI Components

#### 5.1. Task List (`components/TaskList.tsx`)
```typescript
export const TaskList = () => {
    const [tasks, setTasks] = useState<Task[]>([]);

    useEffect(() => {
        const loadTasks = async () => {
            const tasks = await window.tasks.getAll();
            setTasks(tasks);
        };
        loadTasks();

        // Subscribe to task updates
        window.electron.on('task:updated', loadTasks);
        return () => window.electron.off('task:updated', loadTasks);
    }, []);

    return (
        <div className="space-y-4">
            {tasks.map(task => (
                <TaskCard
                    key={task.id}
                    task={task}
                    onSelect={() => {/* Navigate to task */}}
                />
            ))}
        </div>
    );
};
```

#### 5.2. Task Chat Integration (`components/ChatArea.tsx`)
```typescript
interface TaskChatProps extends ChatAreaProps {
    task?: Task;
}

export const ChatArea = ({ task, ...props }: TaskChatProps) => {
    // ... existing chat logic ...

    const onSendMessage = async (input: string) => {
        if (task?.status === TaskStatus.WAITING_FOR_INPUT) {
            await window.tasks.sendInput(task.id, input);
        } else {
            // Regular chat message handling
        }
    };

    // ... rest of the component ...
};
```

### 6. GitHub Integration

#### 6.1. GitHub Webhook Handler (`main/github.ts`)
```typescript
export const handlePullRequestEvent = async (event: WebhookEvent) => {
    if (event.action === 'synchronize' || event.action === 'opened') {
        const task = await taskManager.createTask({
            type: TaskType.GITHUB_PR,
            title: `Review PR #${event.pull_request.number}`,
            metadata: {
                pr: event.pull_request.number,
                repo: event.repository.full_name,
                branch: event.pull_request.head.ref
            }
        });

        await taskManager.startTask(task.id);
    }
};
```

## Implementation Plan

### Phase 1: Core Infrastructure
1. Add task-related database tables
2. Implement TaskManager and TaskRunner
3. Add task-related IPC handlers
4. Create basic task API endpoints

### Phase 2: UI Integration
1. Add TaskList component
2. Enhance ChatArea for task support
3. Add task status indicators
4. Create task details view

### Phase 3: GitHub Integration
1. Add GitHub webhook endpoint
2. Implement PR review task type
3. Add GitHub-specific task tools
4. Create PR review templates

### Phase 4: Advanced Features
1. Add task notifications
2. Implement task search and filtering
3. Add task templates
4. Create task automation rules

## Migration Notes

1. **Database Migration**
   - Create new tables for tasks and events
   - Add foreign keys to link tasks with projects and conversations
   - Add indexes for common queries

2. **State Management**
   - Tasks will be managed by TaskManager in the main process
   - UI will subscribe to task updates via IPC
   - Existing chat state management remains unchanged

3. **Chat Integration**
   - Tasks will reuse existing chat components
   - ChatArea will be enhanced to handle task-specific states
   - Message handling will be routed through TaskRunner for tasks

4. **Project Integration**
   - Tasks can be associated with projects
   - Project context will be available to task tools
   - Project-specific task templates can be created