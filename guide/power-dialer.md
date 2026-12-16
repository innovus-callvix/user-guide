# Power Dialer

Run outbound calling campaigns with a human agent at the wheel — contrast with [AI Campaigns](ai-campaigns.md), where the AI agent calls instead of a person.

Find it under **P. Dialer** in the main left sidebar (owners and admins only, available on Pro plans and above).

---

## Contact Lists

A contact list is a reusable group of people to call — build it once, then use it across one or more campaigns.

1. Go to **Lists** and click **Create Contact List**.
2. Name the list. You can optionally upload a CSV right away, or add contacts one at a time later.
3. If you upload a CSV, map which column is the phone number and which is the name — the app doesn't assume fixed column headers.

Open a list to see its members, add contacts individually, or import another CSV into it.

---

## Call Scripts

A Call Script is a reference an agent can read while on a call — it doesn't do anything automatically, it's purely for the agent's own reference.

1. Go to **Call Scripts** and create one with a name and content.
2. Attach it to a campaign (see below) — it then shows in a panel alongside the live dialer screen whenever that campaign is running.

---

## Voicemail Drops

A Voicemail Drop is a saved greeting — either typed text (converted to speech) or an uploaded audio clip — that agents keep handy for voicemails.

1. Go to **Voicemail Drops** and click **Create Voicemail Drop**.
2. Choose **Text-to-Speech** (type a message) or upload an audio file.
3. Attach it to a campaign the same way as a Call Script.

> Note: a voicemail drop is currently saved for reference only — it isn't played into the call automatically. The agent uses it as a prompt for what to say.

---

## Creating a campaign

Click **New Campaign** on the **Campaigns** page. The setup wizard has four steps:

### 1. General

| Field | What to enter |
|-------|--------------|
| **Campaign Name** | A name for your own reference |
| **Caller ID** | The phone number calls go out from |

### 2. Contact

Pick an existing contact list, or upload a brand-new CSV right here (name + file). Every campaign needs a contact list — this step is required.

### 3. Calling setup

| Field | What it does |
|-------|--------------|
| **Lines per call** (Parallel Dialing) | Dial this many contacts at once per call attempt — whichever one answers first wins, and the rest are hung up. Set to 1 for the classic one-at-a-time dialer, or up to 5 to reach more people per agent-hour. |
| **Assignee** | Which agent(s) work this campaign — limited to agents already assigned to the chosen Caller ID's number |
| **Timezone Dialing** | A daily start/stop time window; contacts are dialed according to their own timezone within that window |
| **Call Script** | The reference script shown to agents while dialing (optional) |
| **Drop Voicemail** | The voicemail drop agents can use (optional) |
| **Cool-Off Period** | A minimum gap, in seconds, an agent must wait between calls |
| **Attempt per Contact** | Maximum reattempts (up to 5) for contacts that didn't connect, how many hours to wait before retrying, and which outcomes qualify for a retry (No Answer, Busy, Failed, Canceled) |
| **Call Dispositions** | Which outcome tags agents can choose from after each call — configured under **Settings → Call & SMS** |

### 4. Review

Confirms your choices, then click **Create**.

Once a campaign starts, its Caller ID, Assignee, and Contact List are locked — changing who gets called or from where mid-run isn't supported. Everything else can still be edited.

---

## Campaign statuses

| Status | What it means |
|--------|--------------|
| **Created** | Set up but not yet started |
| **Active** | Live — an agent can dial through it |
| **Paused** | Temporarily stopped — resume any time |
| **Completed** | Ended — no more dialing |

From the campaign's detail page:
- **Start Campaign** (only while Created) moves it to Active and opens the live dialer session.
- **Pause** / **Resume** toggle between Active and Paused.
- **End** moves an Active or Paused campaign straight to Completed — this can't be undone.

---

## Running a session

Click **Go to Session** (or **Start Campaign**) to open the live dialer screen.

1. Click **Start Dialing** — the app pulls the next contact from the queue.
2. For each contact, click **Call** to dial them, or **Skip** (with an optional reason) to move on without calling.
3. The call itself happens through your softphone widget, same as any other call.
4. Once the call ends, record what happened in the **Call Outcome** form — pick a disposition (e.g. Interested, Callback, Voicemail), add notes, and if it's a callback, set when to call back.
5. The screen advances to the next contact automatically.

A left-hand panel shows what's coming up next in the queue, and a right-hand panel shows the attached Call Script if the campaign has one. Use **Pause Session** / **Resume Session** to step away, and **End Session** to finish and mark the campaign Completed.

The campaign's **Calls** tab (back on the detail page) shows the full contact log with outcomes, and lets you reorder which contacts get dialed first.

---

## Tips for better campaigns

- Start with "Lines per call" at 1 until you're comfortable with the flow, then raise it if your agents need more call volume per hour.
- Keep contact lists focused — one campaign per list makes results easier to read.
- Set up Call Dispositions in **Settings → Call & SMS** before creating a campaign, so agents have the right outcome options from the start.
- Use Timezone Dialing to avoid calling people too early or too late in their own time zone.

---

See [Calling](calling.md) for one-off manual calls, or [AI Campaigns](ai-campaigns.md) for fully automated outbound calling.
