# Hide App: Background Chats & Programmatic Control Design Document

## Problem Statement
Hide's chat functionality currently has a fundamental limitation: users can only actively engage with one chat at a time. When a user switches to a different chat, the ongoing conversation is interrupted and terminated. This limitation stems from our current architecture where chat management is tightly coupled with UI components.

Key issues we need to solve:

* Chat interruption on switching
* No programmatic chat control
* Complex state management in UI
* Limited extensibility

## Current Architecture
The heart of our current implementation lies in the ChatArea component. This component has taken on too many responsibilities, making it difficult to maintain and extend.

Here's how chat management currently works:

```typescript
const onSendMessage = async (input: string) => {
  const { promise, onUpdate } = window.llm.sendMessage(messages, systemPrompt);
  
  const cleanup = onUpdate((message) => {
    onAddMessage(conversationId, message);
  });
  
  try {
    await promise;
  } finally {
    cleanup(); // Chat terminates here when switching away
  }
};
```
## Proposed Architecture
The core idea is to separate chat management from UI rendering by introducing a dedicated ChatManager service. This creates a clean separation of concerns while enabling powerful new features.

Architecture overview:

┌─────────────────┐     ┌──────────────┐     ┌─────────────┐
│     ChatArea    │     │     IPC      │     │ ChatManager │
│  (UI only now)  │────▶│   Layer      │────▶│  Service    │
└─────────────────┘     └──────────────┘     └─────────────┘
         ▲                      ▲                    │
         │                      │                    │
         └──────────────────────┘                    │
              Status updates                         │
              & Messages                             ▼
                                              ┌─────────────┐
                                              │    LLM      │
                                              │  Service    │
                                              └─────────────┘

The ChatManager maintains active chat sessions and coordinates their lifecycle:

```typescript
class ChatManager {
  private activeChats: Map<string, ChatSession>;

  async startChat(conversationId: string, systemPrompt?: string) {
    const session = await this.createSession(conversationId);
    this.broadcastStatus(conversationId, 'running');
    
    try {
      await this.processMessages(session);
    } catch (error) {
      this.handleError(session, error);
    }
  }
}```

Key benefits of this approach:

* Clean separation of concerns
* Background chat processing
* Centralized state management
* Extensible architecture

## ChatArea Transformation
Currently, ChatArea manages the entire chat lifecycle. Here's how we transform it:

```typescript
export const ChatArea = ({ 
  conversation, 
  status,
  onSendMessage,
  onPauseChat,
  onResumeChat,
}: ChatAreaProps) => {
  // Only handles UI state
  const [inputValue, setInputValue] = useState('');

  const handleSend = async (input: string) => {
    if (!input.trim() || status === 'running') return;
    
    try {
      // Delegate to Chat component which uses ChatManager
      await onSendMessage(input);
      setInputValue('');
    } catch (err) {
      console.error('Failed to send message:', err);
    }
  };

  return (
    <div className="flex-1 flex flex-col">
      <ChatHeader>
        <div className="flex items-center justify-between px-4 py-2">
          <ChatTitle>{conversation?.title}</ChatTitle>
          {status !== 'idle' && (
            <ChatControls
              status={status}
              onPause={onPauseChat}
              onResume={onResumeChat}
            />
          )}
        </div>
      </ChatHeader>

      <MessageList 
        messages={conversation?.messages}
        isProcessing={status === 'running'}
      />

      <ChatInput
        value={inputValue}
        onChange={setInputValue}
        onSend={handleSend}
        disabled={status === 'running'}
      />
    </div>
  );
};
```
## ChatManager Service
The ChatManager becomes our central chat orchestrator:

```typescript
export class ChatManager {
  private activeChats: Map<string, {
    abortController: AbortController;
    status: ConversationStatus;
  }>;
  private llmService: LLMService;

  constructor(llmService: LLMService) {
    this.activeChats = new Map();
    this.llmService = llmService;
  }

  async startChat(conversationId: string, systemPrompt?: string): Promise<void> {
    if (this.activeChats.has(conversationId)) {
      throw new Error('Chat is already running');
    }

    const conversation = await getConversationById(conversationId);
    if (!conversation) throw new Error('Conversation not found');

    const abortController = new AbortController();
    this.activeChats.set(conversationId, {
      abortController,
      status: 'running'
    });

    await this.updateChatStatus(conversationId, 'running');

    try {
      const onMessage = (message: CoreMessage) => {
        this.handleNewMessage(conversationId, message);
      };

      await this.llmService.sendMessage(
        conversation.messages,
        systemPrompt,
        onMessage,
        abortController.signal
      );

      await this.updateChatStatus(conversationId, 'completed');
    } catch (error) {
      if (error instanceof AbortError) {
        await this.updateChatStatus(conversationId, 'paused');
      } else {
        console.error(`Chat ${conversationId} error:`, error);
        await this.updateChatStatus(conversationId, 'idle');
      }
    } finally {
      this.activeChats.delete(conversationId);
    }
  }

  async pauseChat(conversationId: string): Promise<void> {
    const chat = this.activeChats.get(conversationId);
    if (!chat) throw new Error('Chat not found or not running');
    
    chat.abortController.abort();
    this.activeChats.delete(conversationId);
    await this.updateChatStatus(conversationId, 'paused');
  }

  async resumeChat(conversationId: string): Promise<void> {
    const conversation = await getConversationById(conversationId);
    if (!conversation) throw new Error('Conversation not found');
    
    if (conversation.status !== 'paused') {
      throw new Error('Can only resume paused chats');
    }

    await this.startChat(conversationId);
  }

  async createProgrammaticChat(options: {
    projectId: string;
    initialMessage?: string;
    metadata?: Record<string, any>;
    systemPrompt?: string;
  }): Promise<string> {
    const conversation = newConversation(options.projectId);
    conversation.metadata = options.metadata || {};

    if (options.initialMessage) {
      conversation.messages.push({
        role: 'user',
        content: options.initialMessage
      });
    }

    await createConversation(conversation);

    if (options.initialMessage) {
      // Start chat automatically if initial message provided
      await this.startChat(conversation.id, options.systemPrompt);
    }

    return conversation.id;
  }

  private async updateChatStatus(conversationId: string, status: ConversationStatus): Promise<void> {
    const conversation = await getConversationById(conversationId);
    if (!conversation) return;

    await updateConversation({
      ...conversation,
      status,
      updatedAt: Date.now()
    });

    this.broadcastStatusUpdate(conversationId, status);
  }

  private async handleNewMessage(conversationId: string, message: CoreMessage): Promise<void> {
    const conversation = await getConversationById(conversationId);
    if (!conversation) return;

    await updateConversation({
      ...conversation,
      messages: [...conversation.messages, message],
      updatedAt: Date.now()
    });

    this.broadcastMessage(conversationId, message);
  }

  private broadcastStatusUpdate(conversationId: string, status: ConversationStatus): void {
    BrowserWindow.getAllWindows().forEach(window => {
      window.webContents.send('chat:statusUpdate', { conversationId, status });
    });
  }

  private broadcastMessage(conversationId: string, message: CoreMessage): void {
    BrowserWindow.getAllWindows().forEach(window => {
      window.webContents.send('chat:messageUpdate', { conversationId, message });
    });
  }
}
```

## IPC Layer
All chat operations go through IPC:

```typescript
// src/main/mcp.ts
export const setupChatHandlers = (chatManager: ChatManager) => {
  ipcMain.handle('chat:start', async (_, { 
    conversationId, 
    systemPrompt 
  }) => {
    return await chatManager.startChat(conversationId, systemPrompt);
  });

  ipcMain.handle('chat:pause', async (_, { conversationId }) => {
    return await chatManager.pauseChat(conversationId);
  });

  ipcMain.handle('chat:resume', async (_, { conversationId }) => {
    return await chatManager.resumeChat(conversationId);
  });

  ipcMain.handle('chat:createProgrammatic', async (_, options) => {
    return await chatManager.createProgrammaticChat(options);
  });
};

// Preload API exposed to renderer
contextBridge.exposeInMainWorld('mcp', {
  chat: {
    start: (conversationId: string, systemPrompt?: string) => 
      ipcRenderer.invoke('chat:start', { conversationId, systemPrompt }),
    
    pause: (conversationId: string) => 
      ipcRenderer.invoke('chat:pause', { conversationId }),
    
    resume: (conversationId: string) => 
      ipcRenderer.invoke('chat:resume', { conversationId }),
    
    createProgrammatic: (options: ProgrammaticChatOptions) => 
      ipcRenderer.invoke('chat:createProgrammatic', options),
    
    onStatusUpdate: (callback: StatusCallback) => 
      ipcRenderer.on('chat:statusUpdate', callback),
    
    onMessage: (callback: MessageCallback) => 
      ipcRenderer.on('chat:messageUpdate', callback)
  }
});
```

## Chat Component
The Chat component becomes our central UI coordinator, managing the relationship between ChatManager (via IPC) and UI components:

```typescript
export const Chat = () => {
  // State
  const [conversations, setConversations] = useState<Conversation[]>([]);
  const [currentConversation, setCurrentConversation] = useState<Conversation | null>(null);
  const [projects, setProjects] = useState<Project[]>([]);
  const [selectedProject, setSelectedProject] = useState<Project | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [chatStatuses, setChatStatuses] = useState<Record<string, ConversationStatus>>({});

  // Load initial data
  useEffect(() => {
    const loadProjects = async () => {
      try {
        const loadedProjects = await window.projects.getAll();
        setProjects(loadedProjects);
      } catch (err) {
        console.error('Error loading projects:', err);
        setError('Failed to load projects');
      }
    };
    loadProjects();
  }, []);

  // Load conversations when project changes
  useEffect(() => {
    if (selectedProject) {
      const loadConversations = async () => {
        try {
          const loadedConversations = await window.conversations.getAll(selectedProject.id);
          setConversations(loadedConversations);
          
          // Initialize status for each conversation
          const statuses: Record<string, ConversationStatus> = {};
          loadedConversations.forEach(c => {
            statuses[c.id] = c.status || 'idle';
          });
          setChatStatuses(statuses);
        } catch (err) {
          console.error('Error loading conversations:', err);
          setError('Failed to load conversations');
        }
      };
      loadConversations();
    } else {
      setConversations([]);
      setChatStatuses({});
    }
  }, [selectedProject]);

  // Listen for chat status updates
  useEffect(() => {
    const handleStatusUpdate = (_: any, { 
      conversationId, 
      status 
    }: { 
      conversationId: string, 
      status: ConversationStatus 
    }) => {
      setChatStatuses(prev => ({
        ...prev,
        [conversationId]: status
      }));
    };

    window.mcp.chat.onStatusUpdate(handleStatusUpdate);
    return () => {
      window.mcp.chat.offStatusUpdate(handleStatusUpdate);
    };
  }, []);

  // Listen for chat messages
  useEffect(() => {
    const handleMessage = (_: any, { 
      conversationId, 
      message 
    }: { 
      conversationId: string, 
      message: CoreMessage 
    }) => {
      // Update conversation in our list
      setConversations(prev => {
        const idx = prev.findIndex(c => c.id === conversationId);
        if (idx === -1) return prev;

        const newConversations = [...prev];
        newConversations[idx] = {
          ...newConversations[idx],
          messages: [...newConversations[idx].messages, message],
          updatedAt: Date.now()
        };
        return newConversations;
      });

      // Update current conversation if it's the active one
      setCurrentConversation(prev => {
        if (!prev || prev.id !== conversationId) return prev;
        return {
          ...prev,
          messages: [...prev.messages, message],
          updatedAt: Date.now()
        };
      });
    };

    window.mcp.chat.onMessage(handleMessage);
    return () => {
      window.mcp.chat.offMessage(handleMessage);
    };
  }, []);

  // Chat management handlers
  const handleSendMessage = async (conversationId: string, message: string) => {
    try {
      // If no conversation exists, create one
      let targetConversation = conversations.find(c => c.id === conversationId);
      if (!targetConversation) {
        if (!selectedProject) throw new Error('No project selected');
        
        const newConv = newConversation(selectedProject.id);
        await window.conversations.create(newConv);
        targetConversation = newConv;
        
        setConversations(prev => [...prev, newConv]);
        setCurrentConversation(newConv);
      }

      // Add user message to conversation
      const userMessage: CoreMessage = {
        role: 'user',
        content: message
      };

      await window.conversations.update({
        ...targetConversation,
        messages: [...targetConversation.messages, userMessage],
        updatedAt: Date.now()
      });

      // Start chat processing
      await window.mcp.chat.start(
        targetConversation.id,
        systemPrompt(selectedProject)
      );

    } catch (err) {
      console.error('Error sending message:', err);
      setError(err instanceof Error ? err.message : 'Failed to send message');
    }
  };

  const handlePauseChat = async (conversationId: string) => {
    try {
      await window.mcp.chat.pause(conversationId);
    } catch (err) {
      console.error('Error pausing chat:', err);
      setError('Failed to pause chat');
    }
  };

  const handleResumeChat = async (conversationId: string) => {
    try {
      await window.mcp.chat.resume(conversationId);
    } catch (err) {
      console.error('Error resuming chat:', err);
      setError('Failed to resume chat');
    }
  };

  const handleDeleteChat = async (conversationId: string) => {
    try {
      await window.conversations.delete(conversationId);
      
      setConversations(prev => 
        prev.filter(c => c.id !== conversationId)
      );
      
      if (currentConversation?.id === conversationId) {
        setCurrentConversation(null);
      }
    } catch (err) {
      console.error('Error deleting chat:', err);
      setError('Failed to delete chat');
    }
  };

  return (
    <div className="flex h-screen">
      <SidebarProvider>
        <AppSidebar
          conversations={conversations.map(c => ({
            ...c,
            status: chatStatuses[c.id] || 'idle'
          }))}
          selectedConversation={currentConversation}
          onSelectConversation={setCurrentConversation}
          projects={projects}
          selectedProject={selectedProject}
          onSelectProject={setSelectedProject}
          onDeleteConversation={handleDeleteChat}
        />
        
        {selectedProject ? (
          <ChatArea
            conversation={currentConversation}
            status={currentConversation ? 
              chatStatuses[currentConversation.id] : 'idle'}
            onSendMessage={(message) => 
              currentConversation && 
              handleSendMessage(currentConversation.id, message)}
            onPauseChat={() => 
              currentConversation && 
              handlePauseChat(currentConversation.id)}
            onResumeChat={() => 
              currentConversation && 
              handleResumeChat(currentConversation.id)}
            project={selectedProject}
            error={error}
            onError={setError}
          />
        ) : (
          <WelcomeScreen />
        )}

        <BackgroundChatsIndicator
          runningChats={conversations.filter(
            c => chatStatuses[c.id] === 'running'
          )}
          onSelectChat={(chatId) => {
            const chat = conversations.find(c => c.id === chatId);
            if (chat) setCurrentConversation(chat);
          }}
        />
      </SidebarProvider>
    </div>
  );
};
```

The Chat component now:

1. Manages UI state for conversations, projects, and chat statuses
2. Coordinates between ChatManager (via IPC) and UI components
3. Handles real-time updates from background chats
4. Provides chat management functions to child components
5. Maintains conversation list synchronization
6. This implementation ensures that:

Chat state is properly synchronized across all components
* Background chats continue running when switching conversations
* UI updates reflect real-time chat status changes
* Error states are properly handled and displayed
* Chat management functions are available throughout the UI
