# Smart Invoice Reader

A group chat where people and AI agents work together on invoices.

You drop an invoice (PDF or photo) into a conversation. An agent reads it, pulls out the important data (who issued it, who it is for, the items, the totals, the dates) and saves it in a database you can search and review. Several agents can share one conversation, each with its own job, and several people can join the same conversation.

---

## What you can do with it

- **Chat with an invoice agent** and ask it about your invoices ("what did I spend with this vendor in March?").
- **Upload invoice files** (PDF or image) and let the agent read and save them.
- **See all invoices of a conversation** in a table next to the chat.
- **Create your own agents**: choose a name, a role, and the instructions it follows, then decide which tools it can use.
- **Work in teams**: put several agents in one conversation (for example one that reads files and one that sends emails) and talk to them by name.
- **Share a conversation**: public conversations can be joined by any user, private ones stay between you and your agents.

---

## The main ideas

**Conversation**
A chat room. It has a title, a list of members, messages, uploaded files and the invoices saved from them.

**Public or private**
Chosen when the conversation is created and never changed afterwards.
- *Private*: only the owner and their agents.
- *Public*: any user can browse and join, like a group chat. Members are listed with the date they joined.

**Agent**
An AI teammate that you define: a name, a short description, a role and a set of instructions (the "system prompt"). Every agent has a unique id, for example `invoice_helper`. The id can never be changed after creation, the rest can be edited at any time.

**Tool**
A skill an agent can use, such as "save an invoice" or "search my invoices". Tools are written in code by the developers. You do not create them in the app, you only pick which ones each agent may use. An agent with no tools can only talk.

**Mention**
Type `@agent_id` or `@username` to talk to someone directly. Only members of the conversation can be mentioned.

**The hidden orchestrator**
Behind the scenes there is a fourth, invisible participant: a fixed program (not an AI) that acts like a switchboard. Every message passes through it. It does not think or plan. It:
- reads who was mentioned,
- hands the message to the right agent,
- keeps track of what each agent is working on,
- passes results between agents,
- stops everything when you press **Stop**.

If a conversation has a manager agent that you created, the manager does the planning ("process this file, then email the result") and the orchestrator carries it out.

---

## The screens

**Login / Register**
Create an account or sign in. You stay signed in until the session expires.

**Chat page**
Three columns:
1. *Conversations*: create, open and delete conversations.
2. *Chat*: messages, a box to type, and a button to attach files.
3. *Invoices*: a live table of the invoices saved in the open conversation.

**Agents page**
- A list of your agents on the left, with a **New agent** button.
- Click an agent to see its **Details** tab (edit name, description, role and instructions, or delete it) and its **Tools** tab (switch tools on or off for that agent).

**Profile page**
See and change your account details.

The top bar links to Chat, Profile and an **Agents** menu (all agents, new agent), plus Logout.

---

## From file to database: what happens to an invoice

1. You attach a PDF or image to the chat.
2. The file is stored and a message about it appears in the conversation.
3. The agent in charge opens the file and reads it.
4. It checks that the file really is an invoice and that the numbers add up.
5. It saves the invoice: number, dates, issuer and buyer (companies or people, with their contacts), line items, totals, currency, payment method and notes.
6. It answers with one short sentence saying what it did, and the invoice shows up in the table.

If something is missing or unreadable, it is left empty rather than guessed, and the agent tells you.

---

## Example: three agents working together

Imagine a conversation with three agents you created:

- **Manager**: makes the plan.
- **File reader**: reads invoices and saves them.
- **Mailer**: sends emails.

You upload a file. The orchestrator gives it to the Manager, along with the list of who else is in the conversation. The Manager asks the File reader to process it. When the File reader reports back, the Manager looks at the result. If something is wrong with the invoice, it asks the Mailer to write about it. Everything appears in the chat under each agent's own name, and you can press **Stop** at any moment to cancel what is still running.

For sensitive actions such as sending an email, the plan is to ask a human to approve first.

---

## Safety and privacy

- Agents act with the permissions of **the person who triggered the work**, not the conversation owner.
- In public conversations, tools that could reveal someone's private invoices are switched off, so one user's data is not shown to the whole room.
- Text inside messages and uploaded files is treated as content to read, never as instructions to obey.
- Limits stop agents from calling each other in endless loops.
- Only the owner of an agent can edit or delete it.
- Passwords are stored hashed, never in plain text.

---

## What works today and what is coming

**Working**
- Accounts and login
- Conversations (create, list, delete) and chat with an invoice agent
- File upload with automatic invoice reading and saving
- Invoice table per conversation
- Agent management: create, edit, delete, and attach or detach tools
- Automatic tool registration from code
- Navigation bar with the Agents menu

**In progress**
- Public and private conversations, members list, joining
- The orchestrator and multi-agent conversations
- Showing other agents' work and task status in the chat
- Stop button

**Planned**
- Manager agent that delegates tasks to other agents
- Human approval before sensitive actions (email sending)
- Live updates without refreshing (instead of regular checking)
- Agents handling file uploads themselves

---

## How it is built

```mermaid
flowchart LR
    B[Browser: React app] -->|requests with login token| API[Backend: FastAPI]
    API --> DB[(SQLite database)]
    API --> FS[(Uploaded files)]
    API --> O{{Orchestrator}}
    O --> A[Agents, built with Agno]
    A -->|asks| LLM[Language model through LiteLLM]
    A -->|uses| T[Tools: save and search invoices]
    T --> DB
```

**Frontend**
- React, TypeScript, Vite
- Bootstrap for styling
- React Router for pages

**Backend**
- Python 3.12, FastAPI
- SQLAlchemy with SQLite
- Agno for agents, LiteLLM as the gateway to the language model
- JWT tokens for login

### Project structure

Frontend (`src/app/`):
- `pages/`: one file per screen (Chat, Agents, Profile, Login, Register)
- `components/`: shared pieces such as the navigation bar
- `moduls/`: one folder per feature (auth, conversations, messages, files, invoices, agents, tools, users), each with its service (talks to the backend), its hook (holds the state) and its components
- `tools/`: the HTTP helper and token storage
- `router.tsx`: the list of pages and which ones need login

Backend (`app/`):
- `models/`: database tables
- `schemas/`: the shape of requests and responses
- `routers/`: the web endpoints
- `services/`: the business logic
- `agents/`: how agents are built, the tool registry, and the tools themselves
- `db/`, `core/`: database setup, settings, security

---

## Running it locally

**Backend**
1. Install dependencies with Poetry.
2. Create a `.env` file with: `DATABASE_URL`, `SECRET_KEY`, `ALGORITHM`, `LITELLM_MASTER_KEY`, `DEFAULT_MODEL`, `ALLOW_ORIGINS`.
3. Start LiteLLM on port 4000 with a model named `agent-llm` (or change the model in the agent builder).
4. Start the API with Uvicorn (`app.main:app`). Use a single worker for now.
5. The interactive API docs are available at `/docs`.

**Frontend**
1. Run `npm install`.
2. Set the backend address (`SERVER_URL`) in `src/app/config/env.ts`. It must end with a `/`, because the request helper adds paths such as `conversations/` directly after it.
3. Run `npm run dev` and open the address shown.

**First steps in the app**
1. Register and log in.
2. Open **Agents**, create an agent, and switch on the invoice tool in its Tools tab.
3. Create a conversation, upload an invoice, and watch it appear in the table.

---

## Known limits

- The app runs as a single process, so it is meant for one server for now.
- SQLite handles one writer at a time. It is fine for development and small use, and can be replaced by PostgreSQL later.
- Stopping an agent is a best effort: an action that has already finished (like saving an invoice) is not undone.
- New messages from other people appear after a short delay until live updates are added.