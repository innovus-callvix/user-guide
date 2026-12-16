# AI Campaigns

An AI Campaign lets your AI agent automatically call a list of contacts — without any human involvement. Use it for appointment reminders, lead follow-ups, surveys, or any outbound outreach at scale.

Find it under **AI Studio → Outbound Campaign** in the left sidebar (available on Pro plans and above).

![AI Campaigns list](screenshots/ai-campaigns-list.png)
*Each campaign card shows its status, contact count, and completion rate*

---

## Creating a campaign

Click **New Campaign** on the Outbound Campaign page.

![Create campaign dialog](screenshots/ai-campaigns-create.png)

Fill in:

| Field | What to enter |
|-------|--------------|
| **Campaign Name** | A name for your own reference (e.g. "Q1 Follow-up") |
| **From Number** | The phone number the AI will call from |
| **AI Agent** | The published agent that will handle the calls |
| **Concurrency** | How many calls this campaign may have in progress at once (1–5) |
| **Max Call Duration** | Every call hangs up automatically once it hits this limit (in seconds) |
| **Ring Timeout** | How long to let a call ring before giving up (5–120 seconds) |
| **Voicemail Message** | Optional — if an answering machine is detected, the AI speaks this message and hangs up. Leave blank to disable voicemail detection. |

Click **Create & Continue** to move to the leads step.

> The AI agent must be **published** before it can be selected here. See [AI Agents](ai-agents.md).

You can change any of these settings later from the campaign's **Edit** button — except the from number, which is fixed once the campaign is created.

---

## Leads & Batches

Every CSV you upload becomes its own **batch** — a self-contained list of contacts with its own schedule, retry rules, and run history. A campaign can hold many batches, and each one runs independently.

![Leads & batches tab](screenshots/ai-campaigns-batches.png)

### Uploading a batch

1. Open the campaign and go to the **Leads & Batches** tab.
2. Click **Upload CSV**. Need the right format? Click **Download Sample** first.
3. The file must have a `number` column (phone number) and may include a `name` column and any custom variable columns. One phone number per row, no duplicates.
4. A batch can hold at most **15 leads** — split larger lists across multiple CSV uploads.
5. Click **Upload Leads** to create the batch.

Each batch appears as its own row — expand it to see its individual leads, or add a few leads one at a time with **Add Leads** instead of a CSV (also capped at 15 leads total per batch).

---

## Sending a batch

Open a batch's row and click **Schedule**. Pick a date and time — to start right away, just pick the current date and time.

![Schedule batch dialog](screenshots/ai-campaigns-schedule-batch.png)

While scheduling, you also set:

| Setting | What it does |
|---------|--------------|
| **Auto retry** | While the batch is running, a failed lead (busy, no answer, etc.) under the maximum attempts is redialed automatically |
| **Maximum attempts** | Total tries a lead may ever get, including the first call and every retry (up to 5) |
| **Retry interval** | How long to wait before auto-retrying a failed lead (minimum 1 hour) |

Once scheduled, the batch's leads are locked — you can't add more until it's cancelled or finishes running. A scheduled batch can still be cancelled before it fires.

---

## Batch statuses

| Status | What it means |
|--------|--------------|
| **Draft** | Created, not yet scheduled |
| **Scheduled** | Draft with a future start time set — hasn't fired yet |
| **Running** | Actively dialling its leads |
| **Paused** | Manually paused — resume any time |
| **Completed** | Every lead has reached a final outcome |
| **Cancelled** | Called off before or during its run; any uncalled leads are marked skipped |

From a running or paused batch, use the **Pause**/**Resume** buttons in its row. A scheduled batch that hasn't started yet can be called off with **Cancel**.

---

## Retrying failed leads

Once a batch is **Completed** and has failed leads left under its attempt limit, a **Retry Failed** button appears. Choose which outcomes to retry — No answer, Busy, Failed, Canceled, or Timeout — and those leads get redialled, up to the batch's maximum attempts.

This is separate from the auto-retry set at scheduling time: auto-retry only runs while the batch is actively dialling, while Retry Failed is a manual action you trigger afterward.

---

## Viewing results

The campaign's **Overview** tab shows real-time stats:

- **Total contacts**, **Completed**, **Contacted**, **Failed**, **No Answer**, **Pending** — with a breakdown by outcome.
- Upcoming retries and when the next one is due.

The **Calls** tab lists every call this campaign has placed; the **Analytics** tab shows performance over time. Click any lead row in a batch to see its outcome, attempt count, and any error.

---

## Tips for better campaigns

- Keep the AI agent's greeting short and clear — callers decide in the first 5 seconds.
- Upload only valid, opted-in phone numbers.
- Test the agent with [Test Agent](ai-agents.md#testing-your-agent) before launching a large campaign.
- Start with one small batch (under 15 contacts) to verify quality before uploading more.
