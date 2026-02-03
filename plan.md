# Implementation Plan – Todo AI Chatbot

## Technical Context

The Todo AI Chatbot is a stateless, agentic system that processes natural language user requests to manage todo tasks. The system follows a strict architecture where all business logic is implemented through MCP (Model Context Protocol) tools, with the AI agent orchestrating these tools to fulfill user requests.

The system consists of:
- Frontend: ChatKit for the user interface
- Backend: FastAPI server handling HTTP requests
- AI Agent: OpenAI Agents SDK managing conversation flow
- MCP Server: Official MCP SDK exposing tools to the agent
- Database: SQLModel with Neon Postgres for persistence

**Architecture Summary**: The system maintains statelessness at the server level while persisting all state in the database. The AI agent communicates with MCP tools to perform operations, ensuring all functionality is exposed through the standardized MCP interface.

## Constitution Check

This implementation plan adheres to all constitutional principles:

- **Natural Language Interface**: The AI agent will interpret and respond to natural language inputs
- **MCP-Only Architecture**: All functionality will be implemented as MCP tools
- **Stateless Server Design**: The FastAPI server remains stateless
- **Persistent State Management**: All data stored in SQLModel/Postgres
- **AI-Agent Driven Implementation**: Claude Code generates all implementation
- **Confirmation-Based Actions**: Critical operations will require user confirmation

## Phase 0: Research & Resolution

### Research Task 1: MCP Tool Implementation Patterns
- **Decision**: How to structure MCP tools for task management operations
- **Rationale**: Need to understand best practices for implementing add_task, list_tasks, complete_task, delete_task, and update_task tools
- **Alternatives considered**: Direct function exposure vs. service layer abstraction

### Research Task 2: Conversation State Management
- **Decision**: How to maintain conversation context across stateless requests
- **Rationale**: Need to ensure the AI agent can maintain context while the server remains stateless
- **Alternatives considered**: Session IDs in database vs. conversation context passing

### Research Task 3: ChatKit Integration Patterns
- **Decision**: How to connect ChatKit frontend with the FastAPI backend
- **Rationale**: Need to establish the communication pattern between UI and backend services
- **Alternatives considered**: WebSocket connections vs. REST API calls

## Phase 1: Data Model & Contracts

### Data Model: Task Entity
- **Fields**: id (UUID), description (string), created_at (timestamp), completed (boolean), completed_at (timestamp, nullable)
- **Validation**: Description must not be empty, timestamps follow ISO format
- **Relationships**: Belongs to a conversation

### Data Model: Conversation Entity
- **Fields**: id (UUID), created_at (timestamp), updated_at (timestamp)
- **Validation**: ID must be unique, timestamps follow ISO format
- **Relationships**: Contains many messages and tasks

### Data Model: Message Entity
- **Fields**: id (UUID), conversation_id (UUID), role (string), content (text), timestamp (timestamp)
- **Validation**: Role must be 'user' or 'assistant', content must not be empty
- **Relationships**: Belongs to a conversation

### API Contracts
- **POST /chat**: Initiates or continues a conversation with the AI agent
- **Request**: { "message": "string", "conversation_id": "optional UUID" }
- **Response**: { "response": "string", "conversation_id": "UUID" }

### MCP Tool Contracts
- **add_task(description: str, conversation_id: str) -> dict**: Creates a new task
- **list_tasks(conversation_id: str) -> list**: Returns all tasks for a conversation
- **complete_task(task_id: str) -> bool**: Marks a task as completed
- **delete_task(task_id: str) -> bool**: Removes a task from the system
- **update_task(task_id: str, description: str) -> dict**: Updates task details

## Phase 2: Architecture & Integration Points

### Integration Point 1: ChatKit UI → Chat API
- **Responsibility**: Frontend sends user messages to backend API
- **Mechanism**: REST API calls with conversation context
- **Data Flow**: User types message → ChatKit sends POST to /chat → Receives AI response

### Integration Point 2: Chat API → AI Agent
- **Responsibility**: Backend forwards conversation to AI agent for processing
- **Mechanism**: OpenAI Agents SDK invocation with conversation history
- **Data Flow**: API receives message → Retrieves conversation history from DB → Passes to AI agent → Gets response

### Integration Point 3: AI Agent → MCP Tools
- **Responsibility**: AI agent invokes appropriate MCP tools based on user intent
- **Mechanism**: MCP SDK tool calling functionality
- **Data Flow**: AI determines intent → Calls relevant MCP tool → Receives result → Forms response

### Integration Point 4: MCP Tools → Database
- **Responsibility**: MCP tools perform CRUD operations on data models
- **Mechanism**: SQLModel ORM operations with Neon Postgres
- **Data Flow**: Tool receives parameters → Validates inputs → Performs database operation → Returns result

## Phase 3: State Management Strategy

### Stateless Server Preservation
- The FastAPI server maintains no session state
- All state is retrieved from the database on each request
- Conversation context is passed via conversation_id in requests

### Conversation History Management
- Full conversation history is retrieved from the database before each AI interaction
- Message entities are stored with each exchange
- History is provided to the AI agent to maintain context

### Task State Persistence
- All task operations are immediately persisted to the database
- Task entities maintain their lifecycle through status flags (completed, etc.)
- Cross-request consistency is ensured through database transactions

## Phase 4: MCP Tool Implementation

### Tool 1: add_task
- **Functionality**: Creates a new task entity in the database
- **Parameters**: task description, conversation ID
- **Validation**: Ensures description is not empty
- **Return**: Created task object with ID

### Tool 2: list_tasks
- **Functionality**: Retrieves all tasks for a specific conversation
- **Parameters**: conversation ID
- **Validation**: Verifies conversation exists
- **Return**: Array of task objects

### Tool 3: complete_task
- **Functionality**: Updates task status to completed
- **Parameters**: task ID
- **Validation**: Verifies task exists and is not already completed
- **Return**: Boolean indicating success

### Tool 4: delete_task
- **Functionality**: Removes a task from the database
- **Parameters**: task ID
- **Validation**: Verifies task exists
- **Return**: Boolean indicating success

### Tool 5: update_task
- **Functionality**: Modifies task description
- **Parameters**: task ID, new description
- **Validation**: Verifies task exists and description is not empty
- **Return**: Updated task object

## Phase 5: Confirmation Mechanism

### Confirmation Trigger Points
- Task deletion operations require explicit user confirmation
- Bulk operations (completing multiple tasks) require confirmation
- Any operation that would result in data loss triggers confirmation

### Confirmation Flow
- AI agent detects destructive intent
- Agent responds with confirmation request to user
- User confirms or denies the action
- If confirmed, MCP tool proceeds; otherwise, operation is cancelled

## Phase 6: Error Handling Strategy

### Database Connection Failures
- Implement retry mechanism with exponential backoff
- Return user-friendly error messages
- Log detailed error information for debugging

### AI Service Unavailability
- Implement graceful degradation with cached responses
- Inform users of temporary service issues
- Queue requests for later processing if possible

### Invalid User Requests
- AI agent identifies ambiguous requests
- System asks for clarification rather than guessing intent
- Provide examples of valid commands to guide users

## Validation Steps

### Pre-Implementation Validation
- Verify all MCP tools conform to defined contracts
- Confirm database schema supports all required operations
- Ensure stateless architecture is maintained throughout

### Post-Implementation Validation
- Test all user scenarios from the specification
- Verify data persistence across server restarts
- Confirm all constitutional principles are followed
- Validate error handling under various failure conditions

## Success Criteria Verification

- Natural language processing achieves 95% accuracy for task operations
- System responds within 3 seconds under normal load
- 90% of ambiguous requests receive clarification prompts
- Zero data loss during system restarts
- Conversations maintain state across sessions
- 100% of destructive operations require confirmation