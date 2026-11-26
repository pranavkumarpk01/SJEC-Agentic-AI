# StayMate build prompts

Build a hotel booking agent with **LangGraph + Streamlit**, one feature at a time. These prompts work in **any AI coding tool**: Claude Code, Claude, ChatGPT, GitHub Copilot, Cursor, Gemini.

Run the steps **in order**. Each one builds on the code from the step before.

| Step | Feature | You'll see |
|---|---|---|
| 0 | Project context | (setup only) |
| 1 | Graph | Chat app + graph diagram |
| 2 | State | Live State panel |
| 3 | Tool calling | 🔧 tool calls on a hotel database |
| 4 | Memory | “Book the usual” works in a new chat |
| 5 | Checkpointing | Refresh the page, the chat survives |
| 6 | Human-in-the-loop | Manager approves bookings on a second page |
| 7 | Test | Checks everything works |

---

## Before you start

You need:
- **Python 3.11+**
- **A Gemini API key** (free) from Google AI Studio: aistudio.google.com → Get API key
- *(Optional backup)* **Ollama** from ollama.com, then `ollama pull qwen2.5:7b`

```bash
mkdir staymate && cd staymate
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```

---

## How to use these prompts in your tool

**Agent tools that edit files for you** (Claude Code, GitHub Copilot agent mode, Cursor agent, Windsurf):
1. Open the `staymate` folder in the tool.
2. Paste **Step 0**, then paste each step's prompt one by one.
3. Let it create or edit the files and run commands.

**Chat tools** (ChatGPT, Claude.ai, Gemini, Copilot chat):
1. Start **one new chat** and keep using it for all steps.
2. Paste **Step 0** first.
3. Paste each step's prompt. Copy every file it returns into your `staymate` folder, **replacing** the old file completely.
4. Run the app yourself (commands below). If you get an error, paste the **full error** back into the same chat and ask it to fix it.
5. If the chat seems to forget your code, paste your current files (listed under each step) together with the prompt.

**Run the app (after step 1):**
```bash
cp .env.example .env              # Windows: copy .env.example .env
# open .env and paste your GOOGLE_API_KEY
pip install -r requirements.txt
streamlit run app.py
```
After any step that changes `requirements.txt`, run `pip install -r requirements.txt` again.

---

## Step 0: Project context (paste this first)

```text
You are helping me build a beginner-friendly teaching project called StayMate: a hotel booking assistant built with Python 3.11, LangGraph, LangChain and Streamlit. I will give you the features one step at a time; each step builds on the previous code.

Rules for every step:
- Keep the code simple, readable and commented for beginners. No extra frameworks, no Docker.
- Files: requirements.txt, .env.example, llm.py, data.py, tools.py, agent.py, app.py, pages/manager.py (create them only when a step needs them).
- LLM: Gemini via langchain-google-genai by default, with Ollama via langchain-ollama as a backup, chosen with LLM_PROVIDER in .env. Read settings with python-dotenv.
- Use current LangGraph APIs (StateGraph, add_messages, ToolNode, interrupt, Command).
- Whenever you change a file, give me the COMPLETE file content with its path as a heading. Never use "..." or "rest of the code unchanged".
- After each step, tell me the exact commands to run and what I should see.
- If you can run commands yourself, run the app and fix any errors before you finish.

Reply "Ready" and wait for step 1.
```

---

## Step 1: Graph

```text
Create a Python project "staymate": a hotel booking assistant built with LangGraph and Streamlit. Add requirements.txt and .env.example (LLM_PROVIDER=gemini|ollama, GOOGLE_API_KEY, GEMINI_MODEL=gemini-2.5-flash, OLLAMA_MODEL=qwen2.5:7b). llm.py: Gemini by default, with Ollama as an automatic fallback. agent.py: a StateGraph with one "agent" node, START → agent → END. app.py: a Streamlit chat UI that shows the graph's Mermaid diagram in the sidebar. Keep the code simple and commented.
```

**Files:** new `requirements.txt`, `.env.example`, `llm.py`, `agent.py`, `app.py`
**You should see:** Run `streamlit run app.py`. A chat opens, the sidebar shows START → agent → END, and a question gets an answer.

---

## Step 2: State

```text
In agent.py, define a TypedDict HotelState: messages (add_messages), guest_name, check_in, check_out, selected_room, booking_id. Add an "extract" node before the agent that uses the LLM with structured output to fill guest_name, check_in and check_out from the latest message (START → extract → agent). In the Streamlit sidebar, add a live "State" panel that shows these values after every message.
```

**Files:** `agent.py`, `app.py`
**You should see:** The sidebar State panel fills in your name and dates as you chat.

---

## Step 3: Tool calling

```text
Add data.py: a SQLite hotel.db seeded with 12 rooms (type, view, floor, price per night) and a bookings table. Add tools.py with @tool functions: check_availability, get_room_price, book_room, cancel_booking, get_my_bookings. Bind the tools to the LLM, add a ToolNode and conditional routing: agent → tools when the LLM calls a tool, tools → agent, otherwise END. Show each tool call in the chat as an expandable "🔧 tool(args)" item.
```

**Files:** new `data.py`, `tools.py`; changes `agent.py`, `app.py`, `requirements.txt`
**You should see:** Ask “Any sea-view rooms this weekend?” and a 🔧 tool call appears in the chat.

---

## Step 4: Memory

```text
Add long-term memory with LangGraph's InMemoryStore (cached with st.cache_resource), namespaced by guest name. Add a save_preference tool (for example "sea view, high floor") and load the guest's saved preferences into the system prompt on every turn. Add a "New conversation" button and a sidebar "Memory" panel, so in a brand-new chat the guest can say "book the usual".
```

**Files:** `agent.py`, `tools.py`, `app.py`
**You should see:** Save a preference, click New conversation, use the same name, say “book the usual”: it remembers.

---

## Step 5: Checkpointing

```text
Compile the graph with SqliteSaver (checkpoints.db) and pass a thread_id in the config. Keep the thread_id in st.query_params and load the chat from the checkpoint instead of st.session_state, so a browser refresh or app restart resumes the same conversation. Add a sidebar "Checkpoints" expander that lists the thread's history (step, node, time).
```

**Files:** `agent.py`, `app.py`, `requirements.txt`
**You should see:** Refresh the browser: the chat is still there. The Checkpoints panel lists steps.

---

## Step 6: Human-in-the-loop

```text
Before book_room or cancel_booking runs, pause the graph with interrupt() and the booking details. The guest chat shows "Waiting for manager approval…" and auto-refreshes every 2 seconds. Add a second Streamlit page, pages/manager.py ("Manager desk"), that lists every thread paused on an interrupt with Approve and Reject buttons that resume it with Command(resume={"approved": True/False}). Share one cached graph between both pages. If rejected, the tool returns "Manager rejected" and the agent tells the guest. Then run the app and fix any errors.
```

**Files:** `tools.py`, `agent.py`, `app.py`, new `pages/manager.py`
**You should see:** Open `localhost:8501` and `localhost:8501/manager` side by side. Book a room as the guest, Approve on the Manager desk, the guest sees the confirmation.

---

## Step 7: Test everything

```text
Test the whole StayMate app end to end and fix anything that fails. Write tests/test_staymate.py with pytest, using a temporary hotel.db and checkpoints.db:
1. Tools: check_availability returns free rooms, get_room_price is nights × price, book_room makes a room unavailable for those dates, cancel_booking frees it, get_my_bookings lists the guest's bookings.
2. Graph: compiles, and the Mermaid diagram contains extract, agent and tools.
3. State: after "I'm Ravi, I need a room from Friday to Sunday", guest_name, check_in and check_out are set.
4. Tool calling: "Any sea-view rooms this weekend?" triggers check_availability.
5. Memory: save a preference in thread A; in a new thread B for the same guest, the preference is in the system prompt.
6. Checkpointing: rebuild the graph from checkpoints.db and the thread's messages are still there; checkpoint history is not empty.
7. Human-in-the-loop: a booking request pauses on interrupt; resume with approved=True creates the booking; a cancel resumed with approved=False leaves the booking unchanged and the reply mentions the manager.
8. LLM: with LLM_PROVIDER=ollama the graph still answers (skip the test if Ollama isn't running).
If you can run commands, run pytest until everything passes, then start the app with `streamlit run app.py --server.headless true` and check http://localhost:8501/_stcore/health returns ok. If you can't run commands, give me the exact commands to run and I'll paste the output back to you.
```

Run it yourself with:
```bash
pip install pytest
pytest -v
```
The tests call the real Gemini API, so your key must be in `.env`.

---

## Demo questions to try

1. “Hi, I'm Ravi. Any sea-view rooms from Friday to Sunday?”
2. “I always like sea view and a high floor, remember that.”
3. “Book the best one.” → Approve it on the Manager desk
4. Refresh the browser → the chat is still there
5. New conversation → “I'm Ravi. Book the usual for next weekend.”
6. “Cancel my first booking.” → Reject it on the Manager desk

---

## If something breaks

| Problem | Fix |
|---|---|
| API key error | `.env` must be in the project folder; restart the app |
| Gemini quota / 429 error | Set `LLM_PROVIDER=ollama` in `.env` and run Ollama |
| `ModuleNotFoundError` | `pip install -r requirements.txt` (with the venv active) |
| Ollama doesn't call tools | Use a tool-calling model: `qwen2.5:7b` or `llama3.1:8b` |
| Approvals never appear | Step 5 must be done before step 6 |
| Want to start clean | Stop the app, delete `checkpoints.db` and `hotel.db` |
| Any other error | Paste the full error into your AI tool: “Fix this error: …” |
