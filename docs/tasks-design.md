# Hide Tasks Design

## Overview
Tasks in Hide are background processes that combine chat functionality with tool execution capabilities. Tasks run in the main Electron process and persist while the app is active, allowing users to close the chat window while the task continues running.

## Core Concepts

### Task
```typescript
interface Task {
  id: string;
  status: TaskStatus;
  created_at: Date;
  updated_at: Date;
  created_by: string;
  project_id: string;      // associated project
  conversation_id: string; // associated chat
  metadata: Record<string, any>;
}

enum TaskStatus {
  PENDING = 'pending',
  RUNNING = 'running',
  WAITING_FOR_INPUT = 'waiting_for_input',
  COMPLETED = 'completed',
  FAILED = 'failed',
  CANCELLED = 'cancelled'
}
```

## Architecture

### 1. Database Schema
```sql
-- Tasks table
CREATE TABLE tasks (
  id TEXT PRIMARY KEY,
  status TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  created_by TEXT NOT NULL,
  project_id TEXT NOT NULL,
  conversation_id TEXT NOT NULL,
  metadata TEXT NOT NULL,
  FOREIGN KEY (project_id) REFERENCES projects(id),
  FOREIGN KEY (conversation_id) REFERENCES conversations(id)
);
```

### 2. Task Service (Main Process)
```typescript
// src/main/services/task.ts
export class TaskService {
  private llmService: LLMService;
  private db: Database;
  private activeTasks: Map<string, Task>;
  private eventEmitter: EventEmitter;

  constructor(llmService: LLMService, db: Database) {
    this.llmService = llmService;
    this.db = db;
    this.activeTasks = new Map();
    this.eventEmitter = new EventEmitter();
    this.resumeIncompleteTasks();
  }

  async createTask(task: CreateTaskRequest): Promise<Task> {
    // Create conversation for the task
    const conversation = await this.createTaskConversation(task);
    
    // Create and store task
    const newTask: Task = {
      id: uuidv4(),
      conversation_id: conversation.id,
      status: 'pending',
      created_at: Date.now(),
      updated_at: Date.now(),
      ...task
    };
    
    await this.saveTask(newTask);
    this.startTask(newTask);
    
    return newTask;
  }

  private async startTask(task: Task) {
    this.activeTasks.set(task.id, task);
    
    try {
      task.status = 'running';
      await this.updateTask(task);

      const conversation = await this.getConversation(task.conversation_id);
      if (!conversation) throw new Error('Task conversation not found');

      // Set up message handler
      const handleMessage = async (message: CoreMessage) => {
        await this.handleTaskMessage(task, message);
      };

      // Run the task
      const { promise } = this.llmService.sendMessage(
        conversation.messages,
        this.getTaskSystemPrompt(task),
        handleMessage
      );

      await promise;
      
      task.status = 'completed';
      await this.updateTask(task);
    } catch (error) {
      task.status = 'failed';
      task.metadata.error = error.message;
      await this.updateTask(task);
    } finally {
      this.activeTasks.delete(task.id);
    }
  }

  private async handleTaskMessage(task: Task, message: CoreMessage) {
    // Update conversation
    await this.appendMessageToConversation(task.conversation_id, message);
    
    // Check for input requests
    if (message.role === 'assistant' && 
        typeof message.content === 'string' && 
        message.content.includes('[waiting_for_input]')) {
      task.status = 'waiting_for_input';
      await this.updateTask(task);
    }
    
    // Notify listeners
    this.eventEmitter.emit('task:message', { taskId: task.id, message });
  }

  async provideTaskInput(taskId: string, input: string) {
    const task = this.activeTasks.get(taskId);
    if (!task) throw new Error('Task not found or not active');
    
    if (task.status !== 'waiting_for_input') {
      throw new Error('Task is not waiting for input');
    }

    // Add user input to conversation
    await this.appendMessageToConversation(task.conversation_id, {
      role: 'user',
      content: input
    });

    // Resume task
    task.status = 'running';
    await this.updateTask(task);
  }

  private async resumeIncompleteTasks() {
    const incompleteTasks = await this.getIncompleteTasks();
    for (const task of incompleteTasks) {
      this.startTask(task);
    }
  }

  // Event subscription methods
  onTaskUpdate(listener: (task: Task) => void): () => void {
    this.eventEmitter.on('task:update', listener);
    return () => this.eventEmitter.off('task:update', listener);
  }

  onTaskMessage(listener: (update: TaskMessageUpdate) => void): () => void {
    this.eventEmitter.on('task:message', listener);
    return () => this.eventEmitter.off('task:message', listener);
  }
}
```

### 3. IPC Interface
```typescript
// src/global.d.ts
interface Window {
  tasks: {
    create: (task: CreateTaskRequest) => Promise<Task>;
    getAll: () => Promise<Task[]>;
    getActive: () => Promise<Task[]>;
    get: (id: string) => Promise<Task>;
    cancel: (id: string) => Promise<void>;
    provideInput: (id: string, input: string) => Promise<void>;
    onUpdate: (callback: (task: Task) => void) => () => void;
    onMessage: (callback: (update: TaskMessageUpdate) => void) => () => void;
  };
}

// src/main/ipc/tasks.ts
export const setupTaskHandlers = (taskService: TaskService) => {
  ipcMain.handle('tasks:create', async (_, task) => {
    return await taskService.createTask(task);
  });

  ipcMain.handle('tasks:getAll', async () => {
    return await taskService.getAllTasks();
  });

  // ... other handlers

  // Set up event forwarding
  taskService.onTaskUpdate((task) => {
    BrowserWindow.getAllWindows().forEach(window => {
      window.webContents.send('tasks:update', task);
    });
  });

  taskService.onTaskMessage((update) => {
    BrowserWindow.getAllWindows().forEach(window => {
      window.webContents.send('tasks:message', update);
    });
  });
};
```

### 4. UI Components

#### TaskList Component
```typescript
// src/components/TaskList.tsx
export const TaskList: React.FC = () => {
  const [tasks, setTasks] = useState<Task[]>([]);

  useEffect(() => {
    // Load initial tasks
    window.tasks.getAll().then(setTasks);

    // Subscribe to updates
    const cleanup = window.tasks.onUpdate((task) => {
      setTasks(current => {
        const index = current.findIndex(t => t.id === task.id);
        if (index === -1) return [...current, task];
        return [
          ...current.slice(0, index),
          task,
          ...current.slice(index + 1)
        ];
      });
    });

    return cleanup;
  }, []);

  return (
    <div className="task-list">
      {tasks.map(task => (
        <TaskCard
          key={task.id}
          task={task}
          onSelect={openTaskChat}
        />
      ))}
    </div>
  );
};
```

#### Enhanced ChatArea
```typescript
// src/components/ChatArea.tsx
export const ChatArea: React.FC<ChatAreaProps> = ({
  conversation,
  task,
  onSendMessage,
}) => {
  // Subscribe to task messages if this is a task chat
  useEffect(() => {
    if (task) {
      const cleanup = window.tasks.onMessage((update) => {
        if (update.taskId === task.id) {
          onAddMessage(conversation.id, update.message);
        }
      });
      return cleanup;
    }
  }, [task?.id]);

  return (
    <div className="chat-area">
      {task && (
        <TaskStatusBar
          task={task}
          onCancel={handleTaskCancel}
        />
      )}
      <MessageList messages={conversation?.messages ?? []} />
      <ChatInput
        onSend={onSendMessage}
        disabled={task?.status === 'completed'}
      />
    </div>
  );
};
```

## GitHub Integration

```typescript
// src/main/integrations/github.ts
export const setupGitHubWebhook = (app: Express) => {
  app.post('/webhooks/github', async (req, res) => {
    const { body } = req;
    
    if (body.action === 'workflow_run' && body.workflow_run.conclusion === 'failure') {
      const task = {
        title: `Fix: ${body.workflow_run.name} failure`,
        type: 'github_pr_check',
        priority: 'high',
        project_id: findProjectForRepo(body.repository.full_name),
        metadata: {
          repo: body.repository.full_name,
          workflow: body.workflow_run.name,
          run_id: body.workflow_run.id,
          logs_url: body.workflow_run.logs_url
        }
      };
      
      await taskService.createTask(task);
    }
    
    res.sendStatus(200);
  });
};
```

## Implementation Plan

### Phase 1: Core Task System
1. Add tasks table to database
2. Implement TaskService
3. Set up IPC handlers
4. Create basic UI components

### Phase 2: Task UI
1. Implement TaskList component
2. Enhance ChatArea for tasks
3. Add task creation form
4. Create task status indicators

### Phase 3: GitHub Integration
1. Set up webhook endpoint
2. Implement PR check task type
3. Add GitHub-specific task UI
4. Test integration flow

### Phase 4: Polish
1. Add task filters and search
2. Implement task templates
3. Add task history view
4. Improve error handling

## Limitations

1. Tasks only run while the app is active
2. No task persistence across app restarts
3. Limited to local machine resources
4. No distributed task execution

These limitations are acceptable for the initial implementation and can be addressed in future versions if needed.
