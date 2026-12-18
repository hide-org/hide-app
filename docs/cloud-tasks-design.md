# Hide Cloud Tasks Architecture

## Overview
Hide Cloud Tasks is a distributed system that enables persistent, long-running AI tasks that continue execution regardless of the desktop client state. The system consists of a cloud service (Hide Task Server) and enhanced desktop client that communicate via REST API and WebSocket connections.

## Core Components

### 1. Hide Task Server
Cloud service responsible for task execution, state management, and real-time communication with clients.

#### Key Responsibilities:
- Task lifecycle management
- Real-time communication with clients
- Integration webhook handling
- LLM interaction orchestration
- State persistence
- Authentication and authorization

#### Core Services:

```typescript
interface TaskServer {
  // Task Management
  createTask(task: CreateTaskRequest): Promise<Task>;
  getTask(id: string): Promise<Task>;
  listTasks(filters: TaskFilters): Promise<Task[]>;
  updateTask(id: string, update: TaskUpdate): Promise<Task>;
  deleteTask(id: string): Promise<void>;
  
  // Real-time Communication
  subscribeToTask(taskId: string, client: WebSocket): void;
  unsubscribeFromTask(taskId: string, client: WebSocket): void;
  broadcastTaskUpdate(taskId: string, update: TaskUpdate): void;
  
  // Chat Management
  createChat(chat: CreateChatRequest): Promise<Chat>;
  sendMessage(chatId: string, message: Message): Promise<void>;
  subscribeToChatUpdates(chatId: string, client: WebSocket): void;
}
```

#### Data Models:

```typescript
interface Task {
  id: string;
  title: string;
  status: TaskStatus;
  type: TaskType;
  priority: TaskPriority;
  created_at: Date;
  updated_at: Date;
  created_by: string;
  project_id: string;
  chat_id: string;
  metadata: Record<string, any>;
  environment: TaskEnvironment;
}

enum TaskStatus {
  PENDING = 'pending',
  RUNNING = 'running',
  WAITING_FOR_INPUT = 'waiting_for_input',
  COMPLETED = 'completed',
  FAILED = 'failed',
  CANCELLED = 'cancelled'
}

interface TaskEnvironment {
  variables: Record<string, string>;
  tools: Tool[];
  permissions: Permission[];
}

interface Chat {
  id: string;
  task_id?: string; // Optional: only for task-associated chats
  messages: Message[];
  metadata: Record<string, any>;
  created_at: Date;
  updated_at: Date;
}

interface Message {
  id: string;
  chat_id: string;
  role: 'user' | 'assistant' | 'system' | 'tool';
  content: string | ToolCall[];
  created_at: Date;
}
```

### 2. Enhanced Desktop Client
The Hide desktop app enhanced with real-time capabilities and task management features.

#### Key Changes:

1. **WebSocket Client Manager**
```typescript
class WebSocketManager {
  private taskSocket: WebSocket;
  private chatSocket: WebSocket;
  private reconnectTimeout: number = 1000;
  
  constructor() {
    this.initializeTaskSocket();
    this.initializeChatSocket();
  }
  
  private initializeTaskSocket() {
    this.taskSocket = new WebSocket(`${HIDE_SERVER_URL}/tasks/stream`);
    this.setupSocketHandlers(this.taskSocket, 'task');
  }
  
  private initializeChatSocket() {
    this.chatSocket = new WebSocket(`${HIDE_SERVER_URL}/chats/stream`);
    this.setupSocketHandlers(this.chatSocket, 'chat');
  }
  
  private setupSocketHandlers(socket: WebSocket, type: 'task' | 'chat') {
    socket.onmessage = (event) => this.handleMessage(event, type);
    socket.onclose = () => this.handleDisconnect(type);
    socket.onerror = (error) => this.handleError(error, type);
  }
  
  private async handleDisconnect(type: 'task' | 'chat') {
    await sleep(this.reconnectTimeout);
    this.reconnectTimeout *= 2; // Exponential backoff
    if (type === 'task') this.initializeTaskSocket();
    else this.initializeChatSocket();
  }
  
  // Subscribe to specific task/chat updates
  subscribeToTask(taskId: string) {
    this.taskSocket.send(JSON.stringify({
      type: 'subscribe',
      taskId
    }));
  }
  
  subscribeToChat(chatId: string) {
    this.chatSocket.send(JSON.stringify({
      type: 'subscribe',
      chatId
    }));
  }
}
```

2. **Task Management UI Components**
```typescript
// TaskList component for showing active tasks
const TaskList: React.FC = () => {
  const [tasks, setTasks] = useState<Task[]>([]);
  const wsManager = useWebSocketManager();
  
  useEffect(() => {
    // Initial load
    loadTasks();
    
    // Subscribe to task updates
    wsManager.on('task:update', handleTaskUpdate);
    return () => wsManager.off('task:update', handleTaskUpdate);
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

// Enhanced ChatArea component
const ChatArea: React.FC<ChatAreaProps> = ({
  conversation,
  task,
  onSendMessage,
}) => {
  const wsManager = useWebSocketManager();
  
  useEffect(() => {
    if (conversation) {
      wsManager.subscribeToChat(conversation.id);
    }
  }, [conversation?.id]);
  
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

## Communication Protocol

### WebSocket Messages

1. **Task Updates**
```typescript
interface TaskUpdateMessage {
  type: 'task:update';
  payload: {
    taskId: string;
    status: TaskStatus;
    progress?: number;
    error?: string;
    needsInput?: boolean;
    metadata?: Record<string, any>;
  };
}
```

2. **Chat Messages**
```typescript
interface ChatMessage {
  type: 'chat:message';
  payload: {
    chatId: string;
    message: Message;
  };
}
```

3. **Subscriptions**
```typescript
interface SubscribeMessage {
  type: 'subscribe';
  payload: {
    type: 'task' | 'chat';
    id: string;
  };
}
```

### REST API Endpoints

```typescript
// Tasks
POST   /api/v1/tasks              // Create task
GET    /api/v1/tasks              // List tasks
GET    /api/v1/tasks/:id          // Get task details
PUT    /api/v1/tasks/:id          // Update task
DELETE /api/v1/tasks/:id          // Delete task
POST   /api/v1/tasks/:id/input    // Provide user input

// Chats
POST   /api/v1/chats              // Create chat
GET    /api/v1/chats/:id          // Get chat history
POST   /api/v1/chats/:id/messages // Send message

// Webhooks
POST   /webhooks/github           // GitHub integration
POST   /webhooks/:integration     // Other integrations
```

## Security

### Authentication
1. **API Authentication**
   - JWT-based authentication for REST API calls
   - API keys for webhook endpoints
   - Token-based WebSocket authentication

2. **Authorization**
   - Role-based access control for tasks
   - Project-based permissions
   - Tool execution permissions

### Data Security
1. **Encryption**
   - All communication over HTTPS/WSS
   - Sensitive data encryption at rest
   - Secure credential storage

2. **Rate Limiting**
   - API rate limiting per user/client
   - WebSocket message rate limiting
   - Concurrent task limits

## Error Handling

1. **WebSocket Reconnection**
   - Automatic reconnection with exponential backoff
   - Message queue for offline period
   - State reconciliation after reconnect

2. **Task Recovery**
   - Automatic task recovery after failures
   - State persistence for interrupted tasks
   - Configurable retry policies

3. **Error Reporting**
   - Structured error responses
   - Detailed error logging
   - Error tracking and monitoring

## Implementation Plan

### Phase 1: Core Infrastructure
1. Set up Hide Task Server
2. Implement WebSocket infrastructure
3. Create basic task management API
4. Add authentication system

### Phase 2: Desktop Client Updates
1. Add WebSocket client manager
2. Update chat components for real-time
3. Create task management UI
4. Implement offline support

### Phase 3: Task System
1. Implement task execution engine
2. Add task type handlers
3. Create task monitoring system
4. Implement user input handling

### Phase 4: Integration
1. Add GitHub webhook support
2. Create integration framework
3. Implement task templates
4. Add task automation features

## Migration Strategy

1. **Database Updates**
   - Add tasks and environments tables
   - Update chat schema for task association
   - Add WebSocket support tables

2. **API Changes**
   - Version new API endpoints (/api/v1/*)
   - Maintain backward compatibility
   - Gradual feature rollout

3. **Client Updates**
   - Progressive enhancement
   - Backward compatible changes
   - Phased rollout to users