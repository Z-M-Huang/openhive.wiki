# OpenHive - Core Interfaces

All external dependencies accessed through Go interfaces for 100% test coverage via mocking.

**ID Convention:** Methods accepting `teamID` expect a TID (`tid-xxx-xxx`). Methods accepting `teamName` expect a human-readable name (`"backend-team"`). Config files use names; wire protocol uses TIDs. Go resolves name→TID at config load time.

## Config Management

```go
// internal/config/interfaces.go

type ConfigManager interface {
    // Master config
    LoadMaster() (*MasterConfig, error)
    SaveMaster(cfg *MasterConfig) error
    ValidateMaster(cfg *MasterConfig) error
    WatchMaster(callback func(*MasterConfig)) error

    // Provider presets (data/providers.yaml)
    LoadProviders() (*ProvidersConfig, error)
    SaveProviders(cfg *ProvidersConfig) error
    ValidateProviders(cfg *ProvidersConfig) error
    WatchProviders(callback func(*ProvidersConfig)) error

    // Team configs
    LoadTeam(teamName string) (*TeamConfig, error)
    SaveTeam(teamName string, cfg *TeamConfig) error
    ValidateTeam(cfg *TeamConfig) error
    ListTeams() ([]string, error)
    CreateTeamDir(teamName string) error  // creates data/teams/<name>/ + team.yaml + agents/ + skills/ (NOT workspace — workspaces are separate at data/workspaces/)
    DeleteTeamDir(teamName string) error
    WatchTeam(teamName string, callback func(*TeamConfig)) error

    // Org chart (derived from team configs)
    GetOrgChart() (*OrgChart, error)
    GetAgentByAID(aid string) (*AgentConfig, error)
    GetTeamForAgent(aid string) (string, error)  // which team container does this agent run in
    GetLeadTeams(aid string) ([]string, error)   // which teams does this agent lead
}
```

## Agent Registry

```go
// internal/domain/agent.go

type AgentRegistry interface {
    // Agent lookup by AID
    GetAgent(aid string) (*Agent, error)
    ListAgents() ([]*Agent, error)

    // Agent-team relationships
    GetHomeTeam(aid string) (string, error)       // team where agent runs as member
    GetLedTeams(aid string) ([]string, error)      // teams where agent is the lead
    IsAuthorized(fromAID, toAID string) bool       // can fromAID communicate with toAID?

    // Org chart queries
    GetTeamMembers(teamName string) ([]*Agent, error)
    GetTeamLead(teamName string) (*Agent, error)
    GetSupervisor(aid string) (*Agent, error)      // agent's team lead
    GetSubordinates(aid string) ([]*Agent, error)  // agents this one manages (as team lead)

    // Refresh from config files
    Reload() error
}
```

## Go Orchestrator

```go
// internal/orchestrator/interfaces.go

type GoOrchestrator interface {
    // Task dispatch (top-down)
    DispatchTask(ctx context.Context, task *Task) error
    CancelTask(ctx context.Context, taskID string) error
    GetTaskStatus(ctx context.Context, taskID string) (*TaskStatus, error)

    // Result handling (bottom-up)
    HandleTaskResult(ctx context.Context, result *TaskResult) error
    HandleEscalation(ctx context.Context, escalation *Escalation) error
    HandleCallback(ctx context.Context, callback *TaskCallback) error

    // Inter-container message routing
    RouteMessage(ctx context.Context, fromAID string, toAID string, msg *AgentMessage) error

    // Hierarchy enforcement
    ValidateRoute(fromAID, toAID string) error  // check if communication is allowed
}
```

## WebSocket Hub

```go
// internal/ws/interfaces.go

// WSHub manages all WebSocket connections to containers.
type WSHub interface {
    // Connection management
    RegisterContainer(teamID string, conn *websocket.Conn) error
    UnregisterContainer(teamID string) error
    GetConnection(teamID string) (*websocket.Conn, error)
    IsConnected(teamID string) bool

    // Send messages to containers
    SendToContainer(ctx context.Context, teamID string, msg *WSMessage) error

    // Handle incoming messages from containers
    OnMessage(handler func(teamID string, msg *WSMessage))

    // Lifecycle
    Start(ctx context.Context) error
    Stop(ctx context.Context) error
}

// WSMessage is the internal Go representation for routing.
// The wire format is flat JSON with "type" at the top level (see [[WebSocket Protocol]]).
// Data holds the raw JSON body for type-specific deserialization after reading the type field.
type WSMessage struct {
    Type string          `json:"type"`
    Data json.RawMessage `json:"-"` // raw bytes for type-specific unmarshal, not serialized directly
}
```

## Container Management

```go
// internal/container/interfaces.go

type ContainerRuntime interface {
    CreateContainer(ctx context.Context, config ContainerConfig) (string, error)
    StartContainer(ctx context.Context, id string) error
    StopContainer(ctx context.Context, id string, timeout time.Duration) error
    RemoveContainer(ctx context.Context, id string) error
    ContainerLogs(ctx context.Context, id string) (io.ReadCloser, error)
    InspectContainer(ctx context.Context, id string) (*ContainerInfo, error)
    ListContainers(ctx context.Context, labels map[string]string) ([]ContainerInfo, error)
    EnsureNetwork(ctx context.Context, name string) error
    ImageExists(ctx context.Context, image string) (bool, error)
}

type ContainerManager interface {
    EnsureRunning(ctx context.Context, teamName string) (*ContainerInfo, error)
    Stop(ctx context.Context, teamName string) error
    Cleanup(ctx context.Context) error  // remove orphans
    ListRunning(ctx context.Context) ([]ContainerStatus, error)
    GetLogs(ctx context.Context, teamName string) (io.ReadCloser, error)
}
```

## Heartbeat Monitor

```go
// internal/orchestrator/heartbeat.go

type HeartbeatMonitor interface {
    // Track heartbeats from containers
    RecordHeartbeat(teamID string, hb *Heartbeat) error

    // Query agent status
    GetAgentStatus(aid string) (*AgentStatus, error)
    GetTeamStatus(teamID string) ([]*AgentStatus, error)
    GetAllStatus() (map[string][]*AgentStatus, error)

    // Health monitoring
    GetUnhealthyContainers() ([]string, error)  // no heartbeat within 90s (3 missed)
    GetTimedOutAgents() ([]*AgentTimeout, error) // busy past timeout_minutes

    // Lifecycle
    Start(ctx context.Context) error  // starts monitoring goroutine
    Stop(ctx context.Context) error
}

type AgentStatus struct {
    AID           string
    Status        string    // idle, busy, error, starting
    TaskID        string    // if busy
    Detail        string    // current SDK activity (tool use, text generation, etc.)
    ElapsedSecs   int       // if busy, seconds since task started
    LastHeartbeat time.Time
}
```

## SDK Tool Handler

```go
// internal/orchestrator/tools.go

// SDKToolHandler processes tool_call messages from containers (main assistant / team leads).
type SDKToolHandler interface {
    // Handle a tool call from an agent (received via WebSocket)
    HandleToolCall(ctx context.Context, sourceAID string, call *ToolCall) (*ToolResult, error)

    // Register available tools
    GetMainAssistantTools() []ToolDefinition
    GetTeamLeadTools() []ToolDefinition
}
```

## Messaging Channels

```go
// internal/channel/interfaces.go

// ChannelAdapter - implement this interface for any messaging platform.
// No limit on channel types: Discord, WhatsApp, email, Slack, Telegram, SMS, etc.
type ChannelAdapter interface {
    Name() string                                          // "discord", "whatsapp", "email", etc.
    Connect(ctx context.Context) error
    Disconnect(ctx context.Context) error
    IsConnected() bool
    OwnsJID(jid string) bool                               // does this adapter own this JID?
    SendMessage(ctx context.Context, jid string, text string) error
    SetTyping(ctx context.Context, jid string, typing bool) error
}

type MessageCallback func(chatJID string, msg *IncomingMessage)
type MetadataCallback func(chatJID string, metadata *ChatMetadata)

type MessageRouter interface {
    // Register channel adapters (extensible — any number of channels)
    RegisterChannel(adapter ChannelAdapter) error

    // Set callbacks
    OnMessage(cb MessageCallback)
    OnMetadata(cb MetadataCallback)

    // Route outbound message to correct channel
    SendResponse(ctx context.Context, jid string, text string) error

    // Start/stop message polling loop
    Start(ctx context.Context) error
    Stop(ctx context.Context) error
}
```

## Persistence (GORM Stores)

```go
// internal/store/interfaces.go

type TaskStore interface {
    CreateTask(ctx context.Context, task *Task) error
    GetTask(ctx context.Context, id string) (*Task, error)
    UpdateTask(ctx context.Context, id string, updates map[string]interface{}) error
    ListTasks(ctx context.Context, filter TaskFilter) ([]*Task, int64, error)
    GetTaskDAG(ctx context.Context, rootID string) (*TaskDAG, error)  // full dependency graph
    CreateTaskResult(ctx context.Context, result *TaskResult) error
    CreateTaskEvent(ctx context.Context, event *TaskEvent) error
    ListTaskEvents(ctx context.Context, taskID string) ([]*TaskEvent, error)

    // Dependency management
    AddDependency(ctx context.Context, taskID string, dependsOnID string) error
    GetBlockedTasks(ctx context.Context) ([]*Task, error)
    GetUnblockedTasks(ctx context.Context, parentID string) ([]*Task, error)
}

type MessageStore interface {
    StoreMessage(ctx context.Context, msg *Message) error
    GetMessages(ctx context.Context, chatJID string, since time.Time, limit int) ([]*Message, error)
    GetLastTimestamp(ctx context.Context) (time.Time, error)
    SetLastTimestamp(ctx context.Context, t time.Time) error
    GetAgentTimestamp(ctx context.Context, chatJID string) (time.Time, error)
    SetAgentTimestamp(ctx context.Context, chatJID string, t time.Time) error
}

type LogStore interface {
    CreateLog(ctx context.Context, entry *LogEntry) error
    ListLogs(ctx context.Context, filter LogFilter) ([]*LogEntry, int64, error)
    GetLogCount(ctx context.Context) (int64, error)
    GetOldestLogs(ctx context.Context, limit int) ([]*LogEntry, error)
    DeleteLogs(ctx context.Context, ids []uint) error
    EstimateSize(ctx context.Context) (int64, error)  // bytes
}

type SessionStore interface {
    GetSession(ctx context.Context, teamName string, aid string) (*AgentSession, error)
    SaveSession(ctx context.Context, session *AgentSession) error
    DeleteSession(ctx context.Context, teamName string, aid string) error
    ListSessions(ctx context.Context) ([]*AgentSession, error)
}
```

## Orchestration

```go
// internal/orchestrator/interfaces.go

// Note: Task orchestration is part of GoOrchestrator (see above).
// GoOrchestrator handles both task dispatch and inter-agent routing.

type EventBus interface {
    Publish(ctx context.Context, event Event) error
    Subscribe(ctx context.Context, filter EventFilter) (<-chan Event, func(), error)
}
```

## Crypto

```go
// internal/crypto/interfaces.go

type KeyManager interface {
    Encrypt(plaintext string) (string, error)
    Decrypt(ciphertext string) (string, error)
    IsUnlocked() bool
    Unlock(masterKey string) error

    // Resolve a provider's API key (check env var first, then decrypt inline)
    ResolveAPIKey(apiKeyEnv string, apiKey string) (string, error)
}
```

## Mock Generation

All interfaces mocked via mockery:
```bash
# generate all mocks
mockery --all --with-expecter --output ./internal/mocks
```

Test pattern:
```go
func TestGoOrchestrator_DispatchTask(t *testing.T) {
    mockConfig := mocks.NewMockConfigManager(t)
    mockRegistry := mocks.NewMockAgentRegistry(t)
    mockContainer := mocks.NewMockContainerManager(t)
    mockWS := mocks.NewMockWSHub(t)
    mockStore := mocks.NewMockTaskStore(t)
    mockBus := mocks.NewMockEventBus(t)

    orch := orchestrator.New(mockConfig, mockRegistry, mockContainer, mockWS, mockStore, mockBus)

    // Agent-3 dispatches to Team B (Agent-3 leads Team B)
    mockRegistry.EXPECT().IsAuthorized("agt-003", "agt-004").Return(true)
    mockRegistry.EXPECT().GetHomeTeam("agt-004").Return("team-b", nil)
    mockContainer.EXPECT().EnsureRunning(mock.Anything, "team-b").Return(&info, nil)
    mockWS.EXPECT().SendToContainer(mock.Anything, "team-b-id", mock.Anything).Return(nil)

    err := orch.DispatchTask(ctx, task)
    assert.NoError(t, err)
}
```
