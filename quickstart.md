# Quickstart Guide: Todo AI Chatbot

## Prerequisites

- Python 3.10+
- Poetry (dependency management)
- Neon Postgres account
- OpenAI API key
- MCP-compatible AI agent environment

## Setup Instructions

### 1. Environment Configuration

```bash
# Clone the repository
git clone <repository-url>
cd todo-ai-chatbot

# Install dependencies
poetry install

# Activate virtual environment
poetry shell
```

### 2. Environment Variables

Create a `.env` file in the project root with the following variables:

```env
OPENAI_API_KEY=your_openai_api_key_here
DATABASE_URL=postgresql://username:password@ep-xxxxxx.us-east-1.aws.neon.tech/chatbot_db
MCP_SERVER_HOST=localhost
MCP_SERVER_PORT=8080
```

### 3. Database Setup

```bash
# Run database migrations
poetry run alembic upgrade head
```

### 4. Starting Services

#### Start the MCP Server
```bash
poetry run python -m mcp.server
```

#### Start the FastAPI Application
```bash
poetry run uvicorn app.main:app --reload --port 8000
```

#### Start the Chat Interface
```bash
# If using a web-based ChatKit interface
cd frontend
npm install
npm run dev
```

## Architecture Overview

The Todo AI Chatbot follows a stateless, agentic architecture:

```
[ChatKit UI] ↔ [FastAPI Server] ↔ [OpenAI Agent] ↔ [MCP Tools] ↔ [SQLModel/Neon Postgres]
```

- **ChatKit UI**: Provides the user interface for interacting with the chatbot
- **FastAPI Server**: Stateless API server that handles HTTP requests
- **OpenAI Agent**: Processes natural language and orchestrates MCP tools
- **MCP Tools**: Expose business logic as callable tools for the agent
- **SQLModel/Neon Postgres**: Persistent storage for tasks, conversations, and messages

## Making Your First Request

Once all services are running:

1. Navigate to the ChatKit interface (usually at http://localhost:3000)
2. Type a natural language command like "Add a task to buy groceries"
3. The system will process your request and respond accordingly

## Available MCP Tools

The system exposes the following MCP tools:

- `add_task(description: str, conversation_id: str)`: Creates a new task
- `list_tasks(conversation_id: str)`: Lists all tasks for a conversation
- `complete_task(task_id: str)`: Marks a task as completed
- `delete_task(task_id: str)`: Deletes a task (with confirmation)
- `update_task(task_id: str, description: str)`: Updates a task description

## Troubleshooting

### Common Issues

1. **Database Connection Errors**
   - Verify your Neon Postgres credentials in `.env`
   - Ensure the database is accessible from your network

2. **AI Agent Not Responding**
   - Check that your OpenAI API key is valid
   - Verify the agent service is running

3. **MCP Tools Not Available**
   - Confirm the MCP server is running and accessible
   - Check that tool definitions match expected contracts

### Logging and Monitoring

- Application logs are available in the console where services are running
- Database queries are logged in DEBUG mode
- MCP tool invocations are logged for debugging purposes