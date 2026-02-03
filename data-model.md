# Data Model Specification: Todo AI Chatbot

## Entity: Task

**Description**: Represents a user's todo item that can be managed through the chatbot.

**Fields**:
- id (UUID, Primary Key): Unique identifier for the task
- description (String, NOT NULL): The text description of the task
- created_at (DateTime, NOT NULL): Timestamp when the task was created
- completed (Boolean, NOT NULL, DEFAULT: false): Flag indicating if the task is completed
- completed_at (DateTime, NULLABLE): Timestamp when the task was marked as completed
- conversation_id (UUID, NOT NULL, Foreign Key): Reference to the conversation this task belongs to

**Validation Rules**:
- Description must be between 1 and 500 characters
- ID must be a valid UUID
- created_at must be a valid ISO 8601 datetime
- completed must be a boolean value
- conversation_id must reference an existing conversation

**State Transitions**:
- Pending (completed = false) → Completed (completed = true) when complete_task tool is called

## Entity: Conversation

**Description**: Represents a session of interaction between a user and the chatbot.

**Fields**:
- id (UUID, Primary Key): Unique identifier for the conversation
- created_at (DateTime, NOT NULL): Timestamp when the conversation was initiated
- updated_at (DateTime, NOT NULL): Timestamp when the conversation was last updated

**Validation Rules**:
- ID must be a valid UUID
- created_at must be a valid ISO 8601 datetime
- updated_at must be a valid ISO 8601 datetime and >= created_at

## Entity: Message

**Description**: Represents individual exchanges in a conversation between user and chatbot.

**Fields**:
- id (UUID, Primary Key): Unique identifier for the message
- conversation_id (UUID, NOT NULL, Foreign Key): Reference to the conversation this message belongs to
- role (String, NOT NULL): Either 'user' or 'assistant' indicating who sent the message
- content (Text, NOT NULL): The actual text content of the message
- timestamp (DateTime, NOT NULL): When the message was sent

**Validation Rules**:
- ID must be a valid UUID
- conversation_id must reference an existing conversation
- role must be either 'user' or 'assistant'
- content must be between 1 and 10,000 characters
- timestamp must be a valid ISO 8601 datetime

## Relationships

**Conversation → Task** (One-to-Many):
- A conversation can have multiple tasks
- Each task belongs to exactly one conversation
- When a conversation is deleted, all associated tasks are also deleted (CASCADE)

**Conversation → Message** (One-to-Many):
- A conversation can have multiple messages
- Each message belongs to exactly one conversation
- When a conversation is deleted, all associated messages are also deleted (CASCADE)

## Indexes

- Task table: Index on conversation_id for efficient retrieval of tasks by conversation
- Task table: Index on completed for efficient filtering of completed vs pending tasks
- Message table: Index on conversation_id for efficient retrieval of messages by conversation
- Message table: Index on timestamp for chronological ordering of messages