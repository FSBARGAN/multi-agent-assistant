<h1 align="center">🤖 Multi-Agent Assistant</h1>

<p align="center">
  A command-line AI assistant where a coordinator agent delegates work to specialist agents and passes results between them to complete multi-step requests.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/LangChain-Agents-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/OpenAI-GPT--4.1_mini-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI">
  <img src="https://img.shields.io/badge/SQLite-Tasks_DB-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
</p>

---

## ✨ Why I built it

I wanted to understand how AI agents really work under the hood: how they decide which tool to call, how one agent hands work to another, and how results flow between them. So I built a small multi-agent system from scratch instead of using a ready-made assistant.

## 🧠 Architecture

```mermaid
flowchart TD
    U([👤 User]) --> C[🧭 Coordinator Agent]
    C -->|ask_measurement_agent| M[📏 Measurement Agent]
    C -->|ask_file_agent| F[📄 File Agent]
    C -->|ask_database_agent| D[🗄️ Database Agent]
    M --> MT[miles ↔ kilometers]
    F --> FT[list & read files in files/]
    D --> DT[(tasks.db)]
```

| Agent | Role | Tools |
|---|---|---|
| **Coordinator** | Routes requests, keeps the chat history and combines specialist results | `ask_measurement_agent`, `ask_file_agent`, `ask_database_agent` |
| **Measurement** | Converts distances between miles and kilometers | `miles_to_kilometers`, `kilometers_to_miles` |
| **File** | Finds, reads and summarizes text files in `files/` | `list_text_files`, `read_text_file` |
| **Database** | Lists open tasks and creates new ones in SQLite | `list_open_tasks`, `add_task` |

## 🔄 How delegation works

1. The coordinator decides which specialist each part of the request needs.
2. It calls that specialist as a **tool**. The specialist runs its own agent loop and returns an answer.
3. Specialists start fresh on every request, so the coordinator passes along the exact values they need (filenames, numbers, results from earlier steps).
4. When one specialist needs another's result, the coordinator waits for it and includes the actual value in the next request.

Every tool call is printed in the terminal, so you can watch the handoffs happen.

## 💬 Example prompts

| Prompt | What it demonstrates |
|---|---|
| Convert 5 miles to kilometers. | Calls the measurement agent (≈ 8.05 km) |
| Summarize meeting.txt and list the action items. | Reads and summarizes a local file |
| Create a task titled "Review the login page" and assign it to Khalid. | Saves a new open task in SQLite |
| What tasks are open, and who owns them? | Queries the database |
| Compare the action items in meeting.txt with the open tasks. Report any gaps without creating tasks. | Uses the file and database agents in one turn |
| Count Omar's action items in meeting.txt, then convert that count from miles to kilometers. | Passes one specialist's result to another (3 items ≈ 4.83 km) |

## 🚀 Getting started

**Requirements:** Python 3.11+, the SQLite command-line tool and an OpenAI API key.

```bash
# 1. Install dependencies
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 2. Create the tasks database
sqlite3 tasks.db < schema.sql

# 3. Set your API key (input is hidden) and run
read -rs "OPENAI_API_KEY?OpenAI API key: "   # zsh; in bash use: read -rsp "OpenAI API key: " OPENAI_API_KEY
export OPENAI_API_KEY
python agent.py
```

A sample document is already included at `files/meeting.txt`. Enter one prompt per line, and type `exit` to quit.

## 🗂️ Project structure

```
├── agent.py           # Tools, specialist agents, coordinator and chat loop
├── schema.sql         # tasks table
├── files/
│   └── meeting.txt    # Sample document for the file agent
└── requirements.txt
```

## 🔐 Data and credentials

- Tool results, including file contents and database records, are sent to the OpenAI API, so use sample data for demos.
- Keep your API key, `.env`, `.venv/`, `tasks.db` and `tasks.db-*` out of Git.
- Tasks persist in `tasks.db`; chat history lasts only for the current session.
