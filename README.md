# AgentSwarm Backend

A multi-agent system built with FastAPI and LangChain, featuring task management, scheduling, and communication capabilities.

## Features

- **Task Management**: Create, update, and track tasks with priorities and deadlines
- **Schedule Management**: Schedule events, find available time slots, and manage calendar conflicts
- **Communication Management**: Process messages, draft responses, and prioritize communications
- **Agent Coordination**: Intelligent routing and coordination between multiple agents
- **Testing Framework**: Comprehensive test suite for validating agent behavior

## Tech Stack

- **Backend**: Python FastAPI
- **Agents**: OpenAI GPT-4 + LangChain
- **Database**: SQLite with SQLAlchemy ORM
- **Testing**: pytest with async support

## Setup

1. Clone the repository:
```bash
git clone https://github.com/yourusername/agentswarm.git
cd agentswarm
```

2. Create a virtual environment and install dependencies:
```bash
python -m venv venv
source venv/bin/activate # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

3. Create a `.env` file with your configuration:
```env
OPENAI_API_KEY=your_api_key_here
DATABASE_URL=sqlite:///agentswarm.db
DEBUG_MODE=True
```

4. Initialize the database:
```bash
python -c "from backend.database import init_db; init_db()"
```

## Running the Application

Start the FastAPI server:
```bash
uvicorn backend.main:app --reload
```

The API will be available at `http://localhost:8000`

## API Endpoints

### Main Endpoints

- `POST /chat`: Main chat endpoint for agent interaction
- `GET /agents/status`: Get status of all agents
- `POST /tasks`: Create a new task
- `POST /events`: Create a new calendar event
- `POST /messages`: Create a new message

### Test Endpoints

- `POST /test/task`: Test task agent directly
- `POST /test/schedule`: Test schedule agent directly
- `POST /test/communication`: Test communication agent directly
- `GET /health`: Health check endpoint

## Testing

Run the test suite:
```bash
pytest backend/tests/
```

## Example Usage

### Creating a Task

```bash
curl -X POST "http://localhost:8000/tasks" \
-H "Content-Type: application/json" \
-d '{
"title": "Complete project proposal",
"description": "Write up the project proposal document",
"deadline": "2024-03-01T17:00:00Z",
"priority": 1,
"user_id": 1
}'
```

### Scheduling an Event

```bash
curl -X POST "http://localhost:8000/events" \
-H "Content-Type: application/json" \
-d '{
"title": "Team Meeting",
"start_time": "2024-02-20T10:00:00Z",
"end_time": "2024-02-20T11:00:00Z",
"description": "Weekly team sync",
"user_id": 1
}'
```

### Chat with Agents

```bash
curl -X POST "http://localhost:8000/chat" \
-H "Content-Type: application/json" \
-d '{
"message": "I need to schedule a meeting to discuss the project proposal",
"context": {}
}'
```

## Project Structure

```
backend/
├── agents/
│ ├── base_agent.py
│ ├── task_agent.py
│ ├── schedule_agent.py
│ ├── communication_agent.py
│ └── orchestrator.py
├── tests/
│ └── test_agents.py
├── database.py
├── config.py
└── main.py
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

MIT License