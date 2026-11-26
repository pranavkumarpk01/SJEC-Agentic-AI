# StayMate: Agentic AI with LangGraph (session guide)

> **Students:** all build prompts are in [PROMPTS.md](PROMPTS.md). They work in any AI tool: Claude Code, ChatGPT, Claude, Copilot, Cursor.

A hotel booking agent built live, one LangGraph feature at a time. For each feature: explain the concept on the slide → paste that slide's Claude Code prompt → show it working → open the code.

| # | Feature | What students see |
|---|---|---|
| 01 | Graph | Nodes and edges, the graph diagram in the sidebar |
| 02 | State | Live State panel filling from the chat |
| 03 | Tool calling | 🔧 tool calls against a SQLite hotel database |
| 04 | Memory | “Book the usual” working in a brand-new chat |
| 05 | Checkpointing | Refresh / restart and the chat resumes |
| 06 | Human-in-the-loop | Manager Approve / Reject before a booking |

**Stack:** Python · LangGraph · Streamlit · Gemini (default) · Ollama (local backup) · SQLite

---

## 1. Before the session (do this tonight)

### Tools to install
- **Python 3.11+** → `python3 --version`
- **Claude Code** → `npm install -g @anthropic-ai/claude-code`, then run `claude` once and sign in
- **Ollama** (backup LLM) → install from ollama.com, then:
  ```bash
  ollama pull qwen2.5:7b      # small model that supports tool calling
  ollama serve                # if it isn't already running
  ```
- **Gemini API key** → create one at Google AI Studio (aistudio.google.com → Get API key)

### Project folder
```bash
mkdir staymate && cd staymate
python3 -m venv .venv && source .venv/bin/activate
claude          # start Claude Code inside this folder
```
Keep this terminal open; every prompt below is pasted into this same Claude Code session.

### Do a dry run
Run all six prompts once tonight in a throwaway folder, so you know roughly how long each takes and nothing surprises you live. Keep that finished copy as a backup to open if anything breaks during the session.

---

## 2. How to use the prompts

1. Paste **one prompt at a time**, in order (01 → 06). Each prompt builds on the code from the previous one.
2. Wait for Claude Code to finish, then check the “Done when” line for that prompt.
3. Run or refresh the app and show the demo questions.
4. Open the files Claude Code changed and walk through the code.
5. If Claude Code asks permission to run a command (pip install, streamlit), allow it.

**First run only (after prompt 01):**
```bash
cp .env.example .env        # then put your GOOGLE_API_KEY in .env
pip install -r requirements.txt
streamlit run app.py
```
Streamlit reloads on file changes. After prompts that add packages (03, 05), run `pip install -r requirements.txt` again if Claude Code didn't.

---

## 3. LLM setup (Gemini + Ollama backup)

`.env`:
```env
LLM_PROVIDER=gemini            # gemini | ollama
GOOGLE_API_KEY=your-key-here
GEMINI_MODEL=gemini-2.5-flash
OLLAMA_MODEL=qwen2.5:7b
OLLAMA_BASE_URL=http://localhost:11434
```

How it works (`llm.py`):
- `LLM_PROVIDER=gemini` → uses `ChatGoogleGenerativeAI`, wrapped with `.with_fallbacks([ChatOllama(...)])`. If the Gemini call fails (quota, network, bad key), the same request goes to the local Ollama model automatically.
- `LLM_PROVIDER=ollama` → uses only Ollama. Use this if the venue Wi-Fi is bad.
- Tools are bound to both models, so tool calling works either way.

Packages: `langchain-google-genai` (Gemini), `langchain-ollama` (Ollama).

Check the model name: if Google has renamed or retired `gemini-2.5-flash` by session day, change `GEMINI_MODEL` to the current Flash model listed in AI Studio. Nothing else changes.

Quick test before the session:
```bash
curl http://localhost:11434/api/tags          # Ollama is up and the model is listed
```

---

## 4. The six prompts

### Prompt 01: Graph

```text
Create a Python project "staymate": a hotel booking assistant built with LangGraph and Streamlit. Add requirements.txt and .env.example (LLM_PROVIDER=gemini|ollama, GOOGLE_API_KEY, GEMINI_MODEL=gemini-2.5-flash, OLLAMA_MODEL=qwen2.5:7b). llm.py: Gemini by default, with Ollama as an automatic fallback. agent.py: a StateGraph with one "agent" node, START → agent → END. app.py: a Streamlit chat UI that shows the graph's Mermaid diagram in the sidebar. Keep the code simple and commented.
```

**Done when:** `streamlit run app.py` opens a chat; the sidebar shows START → agent → END; a plain question gets an answer from Gemini.

**Demo questions:**
- Hi, what can you help me with?
- What time is check-in usually?

### Prompt 02: State

```text
In agent.py, define a TypedDict HotelState: messages (add_messages), guest_name, check_in, check_out, selected_room, booking_id. Add an "extract" node before the agent that uses the LLM with structured output to fill guest_name, check_in and check_out from the latest message (START → extract → agent). In the Streamlit sidebar, add a live "State" panel that shows these values after every message.
```

**Done when:** The sidebar State panel fills in guest_name / check_in / check_out as you chat. The graph now shows START → extract → agent.

**Demo questions:**
- Hi, I'm Ravi. I need a room from Friday to Sunday.
- Actually make it Saturday to Monday. (watch check_in / check_out change)

### Prompt 03: Tool calling

```text
Add data.py: a SQLite hotel.db seeded with 12 rooms (type, view, floor, price per night) and a bookings table. Add tools.py with @tool functions: check_availability, get_room_price, book_room, cancel_booking, get_my_bookings. Bind the tools to the LLM, add a ToolNode and conditional routing: agent → tools when the LLM calls a tool, tools → agent, otherwise END. Show each tool call in the chat as an expandable "🔧 tool(args)" item.
```

**Done when:** Availability questions show a 🔧 tool item in the chat; `hotel.db` appears; the graph shows the agent ⇄ tools loop.

**Demo questions:**
- Any sea-view rooms this weekend?
- How much is room 204 for 2 nights?
- Show me all suites on a high floor.
- What bookings do I have? (as Ravi)

### Prompt 04: Memory

```text
Add long-term memory with LangGraph's InMemoryStore (cached with st.cache_resource), namespaced by guest name. Add a save_preference tool (for example "sea view, high floor") and load the guest's saved preferences into the system prompt on every turn. Add a "New conversation" button and a sidebar "Memory" panel, so in a brand-new chat the guest can say "book the usual".
```

**Done when:** After saving a preference, click New conversation, use the same guest name and say “book the usual”: the agent knows the preference. The Memory panel shows it.

**Demo questions:**
- I'm Ravi, I always prefer sea view and a high floor. Please remember that.
- (New conversation) I'm Ravi. Book the usual for next weekend.

### Prompt 05: Checkpointing

```text
Compile the graph with SqliteSaver (checkpoints.db) and pass a thread_id in the config. Keep the thread_id in st.query_params and load the chat from the checkpoint instead of st.session_state, so a browser refresh or app restart resumes the same conversation. Add a sidebar "Checkpoints" expander that lists the thread's history (step, node, time).
```

**Done when:** `checkpoints.db` appears; the URL has `?thread_id=...`; refreshing the browser keeps the chat; the Checkpoints expander lists steps.

**Demo questions:**
- Start a booking conversation, then refresh the browser: the chat is still there.
- Stop the app (Ctrl+C), run it again, open the same URL: the chat resumes.
- Open Checkpoints and walk through each saved step.

### Prompt 06: Human-in-the-loop

```text
Before book_room or cancel_booking runs, pause the graph with interrupt() and the booking details. The guest chat shows "Waiting for manager approval…" and auto-refreshes every 2 seconds. Add a second Streamlit page, pages/manager.py ("Manager desk"), that lists every thread paused on an interrupt with Approve and Reject buttons that resume it with Command(resume={"approved": True/False}). Share one cached graph between both pages. If rejected, the tool returns "Manager rejected" and the agent tells the guest. Then run the app and fix any errors.
```

**Done when:** Asking to book or cancel makes the guest chat show “Waiting for manager approval…”, the request appears on the **Manager desk** page, Approve books it and the guest sees the confirmation within a couple of seconds, Reject makes the agent tell the guest.

**How to show it (two windows side by side):**
- Left window: guest chat → `http://localhost:8501`
- Right window: Manager desk → `http://localhost:8501/manager` (also in Streamlit's page menu)

**Demo questions:**
- Guest: “Book room 204 for Friday to Sunday.” → Manager desk: **Approve**
- Guest: “Cancel my booking.” → Manager desk: **Reject**
- Guest: “Book the cheapest deluxe room for tomorrow.” → refresh the guest window while it waits (the pause survives, thanks to checkpointing) → **Approve**

---

## 5. Full demo script (end of session, about 5 minutes)

Run this in one go to show the complete app:

1. “Hi, I'm Ravi. Any sea-view rooms from Friday to Sunday?” → state fills, tool call
2. “I always like sea view and a high floor, remember that.” → memory saved
3. “Book the best one.” → request appears on the Manager desk → **Approve**
4. Refresh the browser → same chat (checkpointing)
5. **New conversation** → “I'm Ravi. Book the usual for next weekend.” → long-term memory → Manager desk **Approve**
6. “Cancel my first booking.” → Manager desk **Reject** → agent explains the manager rejected it
7. Open the Checkpoints panel and the graph diagram as a recap

---

## 6. Testing the app (run this before the session)

### Test prompt for Claude Code
Paste this after prompt 06, in the same Claude Code session:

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
Run pytest until everything passes. Then start the app with `streamlit run app.py --server.headless true`, check http://localhost:8501/_stcore/health returns ok and both pages (chat and Manager desk) load without errors, stop it, and print a short pass/fail checklist.
```

The LLM tests call the real Gemini API, so they need your key in `.env` and use a little quota.

### Manual checklist (2 minutes, just before going live)
- [ ] `streamlit run app.py` starts with no errors
- [ ] Sidebar shows the graph, State, Memory and Checkpoints panels
- [ ] A plain question gets an answer (Gemini works)
- [ ] An availability question shows a 🔧 tool call
- [ ] Booking appears on the Manager desk; Approve → guest sees the confirmation
- [ ] Reject → agent tells the guest
- [ ] Browser refresh keeps the chat
- [ ] New conversation + “book the usual” uses the saved preference
- [ ] Set `LLM_PROVIDER=ollama`, restart, ask one question → answers locally; set it back to `gemini`
- [ ] Delete `checkpoints.db` and `hotel.db` for a clean start

---

## 7. Teaching notes

**Function vs tool:** your code calls a normal function when *you* decide to. A tool is that same function plus a name, a description (the docstring) and an argument schema the LLM can read. The LLM picks which tool to call and with what arguments; it never runs code itself, it returns a tool request and the graph runs it. Without tools you'd hard-code if/else for every possible question.

**Why checkpointing comes before human-in-the-loop:** the graph has to save itself to be able to pause and wait for the manager, for seconds or hours, and continue from the same spot.

---

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| `GOOGLE_API_KEY` errors | Check `.env` is in the project root and the app was restarted |
| Gemini quota / 429 errors | Fallback should kick in; or set `LLM_PROVIDER=ollama` |
| Ollama connection refused | Run `ollama serve`; check `OLLAMA_BASE_URL` |
| Ollama doesn't call tools | Use a tool-calling model (`qwen2.5:7b`, `llama3.1:8b`) |
| Chat lost on refresh | Thread id must be in the URL (`?thread_id=`); prompt 05 does this |
| Approval never shows on Manager desk | `interrupt()` needs a checkpointer, so prompt 05 must be done before 06; both pages must share the same cached graph and `checkpoints.db` |
| Guest doesn't see the approval result | The guest chat auto-refreshes every 2 s; click anywhere or refresh if it's slow |
| Saved preferences gone after restart | Expected: `InMemoryStore` lives in memory. Restarting the app clears it (chats survive, they're in `checkpoints.db`) |
| Want a clean demo | Stop the app, delete `checkpoints.db` and `hotel.db`, start again |
| Something is broken live | Tell Claude Code: “Run the app, read the error and fix it.” |

---

## 9. Links

- LinkedIn and GitHub: QR codes on the last slide
- Instagram: [@pranavbuilds.ai](https://www.instagram.com/pranavbuilds.ai/)
