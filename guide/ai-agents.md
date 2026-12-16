# AI Agents

An AI Agent is an automated voice assistant that answers calls, talks to customers, and responds based on your knowledge base — without needing a human agent on the line.

Find AI Agents under **AI Studio → AI agents** in the left sidebar.

![AI Agents list](screenshots/agent-list.webp)
*Your AI agents are shown as cards — click one to configure it*

---

## Creating an agent

Click **Create Agent** on the AI Agents page. You'll be asked what kind of agent to build:

![Choose agent type](screenshots/ai-agents-wizard-picker.png)

| Option | What it's for |
|--------|--------------|
| **AI Receptionist** | A ready-to-go front desk agent — answers inbound calls, takes messages, and routes callers. Simplest setup, fewer settings to configure. |
| **Custom** | A fully configurable agent for inbound or outbound calls, with full control over its instructions. |
| **Templates** (Support, Sales, Scheduling, etc.) | Pre-filled starting points for common use cases — pick one and adjust from there. |

Each option shows its monthly price before you pick it.

Picking a template or Custom opens a 4-step setup:

1. **Profile** — Name, Description, Call Direction (Inbound or Outbound — not shown for AI Receptionist, which only handles inbound calls), Language, Voice (preview any voice before choosing), Conversation Guidelines (the agent's instructions), and Greeting Message.
2. **Skills** — attach the tasks this agent can perform on calls (see [Skills](#skills) below).
3. **Knowledge** — add documents, a website URL, or a written entry, or pick an existing knowledge base, so the agent can answer questions accurately.
4. **Review** — confirms what happens when you publish (see [Publishing an agent](#publishing-an-agent)), then click **Create Agent**.

---

## Configuring your agent

Click an agent card to open it. The agent page has several tabs across the top.

![Agent configuration tabs](screenshots/ai-agents-config-sidebar.png)

### Configuration

Your agent's core setup — edit any of these any time and click **Save**:

| Field | What to fill in |
|-------|----------------|
| **Agent Name** | The name your team sees in lists |
| **Description** | A short note about what this agent is for |
| **Language** | The language the agent speaks and understands |
| **Voice** | Choose from the available voices, with instant preview |
| **Knowledge** | The knowledge base this agent searches to answer questions |
| **Greeting Message** | The first thing the agent says when a call connects |
| **Conversation Guidelines** | Your instructions to the AI — what to ask, how to respond, what to avoid. Use `{{variable}}` to insert dynamic values. |

**Example conversation guidelines:**
```
You are a friendly support agent for Acme Corp.
Answer questions about our products and pricing.
If asked about billing, transfer to a human agent.
Always be polite and concise.
```

### Skills

Attach the specific tasks your agent can perform during a call:

| Skill | What it does |
|-------|--------------|
| **Take a Message** | Jots down who called and why |
| **Collect Details** | Pulls out specific details you need from the call |
| **Transfer to a Human** | Sends the caller to a specific agent or phone number |
| **Book Appointments** | Checks availability and locks in a time on the call |
| **Answer Questions** | Choose what the agent does when it doesn't know the answer |

Custom agents can also define their own custom actions beyond this list.

### Connected Number

Shows which phone number(s) currently route calls to this agent. If none are connected yet, click **Connect to number** to jump to [assigning a number](#assigning-an-agent-to-a-phone-number).

### Calls, Test Calls, Versions, Analytics

- **Calls** — every real call this agent has handled.
- **Test Calls** — calls made using Test Agent (below).
- **Versions** — history of saved/published versions, with the ability to restore an earlier one.
- **Analytics** — usage and performance metrics for this agent.

---

## Testing your agent

Before going live, test the agent in your browser — no phone call needed.

1. Open the agent's **Configuration** tab and click **Test Agent**.
2. Allow microphone access when prompted.
3. Speak naturally — the agent responds through your speakers in real time.
4. Click **End Session** when done.

![Test agent session](screenshots/ai-agents-test.png)

---

## Publishing an agent

An agent must be **published** before it can handle real calls. Publishing starts a monthly subscription for that agent:

- Billing is **per agent**, charged monthly, and renews automatically.
- You can save and publish unlimited new versions at no extra cost.
- **Unpublish** anytime to pause the agent — you can re-publish within the same billing period without being charged again.

To publish, open the agent and click **Publish** (confirm on the dialog that appears). If you've made changes since the last publish, the button reads **Publish Changes** instead. To take an agent offline, click **Unpublish**.

If a subscription payment fails, the agent shows as **Suspended** — click **Renew** to reactivate it.

---

## Assigning an agent to a phone number

1. Go to **Numbers → [your number]** and scroll to the **AI Voice Agent** section.
2. Select your published agent from the **Assigned Agent** dropdown (or "No agent assigned" to turn it off).

From now on, inbound calls to that number are handled by the AI — this overrides any other call routing you've set up for that number.

![Assign AI agent to number](screenshots/numbers-ai-agent.png)
