# Multi-Agent Assistant

A Python command-line assistant built with LangChain, OpenAI, and SQLite. A coordinator routes requests to three specialists and passes results between them when a request needs multiple steps.

| Agent       | Role                                                                      |
| ----------- | ------------------------------------------------------------------------- |
| Coordinator | Routes requests, keeps the chat history, and combines specialist results. |
| Measurement | Converts distances between miles and kilometers.                          |
| File        | Finds, reads, and summarizes text files in `files/`.                      |
| Database    | Lists open tasks and creates tasks in SQLite when requested.              |

## Getting Started

You’ll need Python 3.11 or later, the SQLite command-line tool, and an OpenAI API key.

### 1. Install dependencies

From the project directory on macOS or Linux, run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install langchain langchain-openai
```

### 2. Set up the database

```bash
sqlite3 tasks.db <<'SQL'
CREATE TABLE IF NOT EXISTS tasks (
    title TEXT NOT NULL,
    owner TEXT NOT NULL,
    status TEXT NOT NULL
);
SQL
```

### 3. Add a sample document

Create `files/meeting.txt` next to `agent.py`:

```text
The team moved the launch from Monday to Thursday because payment testing is incomplete.
Sara will finish payment testing by Wednesday.
Omar will update the launch plan and notify the support team.
```

### 4. Set your API key and run the assistant

On macOS with zsh, run the first command and paste your key when prompted. Then run the remaining commands in the same terminal.

```zsh
read -rs "OPENAI_API_KEY?OpenAI API key: "
export OPENAI_API_KEY
python agent.py
```

Enter one prompt per line. Type `exit` to end the session.

## Example Prompts

| Prompt                                                                                               | What it demonstrates                                                                                    |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Convert 5 miles to kilometers.                                                                       | Calls the measurement agent and returns approximately 8.05 km.                                          |
| Summarize meeting.txt and list the action items.                                                     | Reads a local file and summarizes its contents.                                                         |
| Create a task titled “Review the login page” and assign it to Khalid.                                | Saves a new open task in SQLite.                                                                        |
| What tasks are open, and who owns them?                                                              | Retrieves open tasks from SQLite.                                                                       |
| Compare the action items in meeting.txt with the open tasks. Report any gaps without creating tasks. | Uses the file and database agents in one turn.                                                          |
| Count Omar’s distinct action items in meeting.txt, then convert that count from miles to kilometers. | Passes one specialist’s result to another. The sample file gives two actions, or approximately 3.22 km. |

## How Delegation Works

The coordinator calls tools such as `ask_file_agent` and `ask_database_agent`. Each tool sends a request to its specialist and returns the specialist’s answer. Specialists start with a fresh message list for each request, so the coordinator includes the relevant filenames, values, or results from earlier steps.

Tool calls appear in the terminal so you can inspect the handoffs. Tasks persist in `tasks.db`. Chat history lasts for the current session.

## Data and Credentials

Tool results, including document text and database records, may be sent to the OpenAI API. Use sample data for public demos. Keep API keys, `.env`, `.venv/`, `__pycache__/`, `tasks.db`, and `tasks.db-*` out of Git.
