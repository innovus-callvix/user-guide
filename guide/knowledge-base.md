# Knowledge Base

A Knowledge Base is a source of content your AI agent reads to answer questions. Instead of guessing, the AI searches your knowledge base and gives answers grounded in your actual content.

Find it under **AI Studio → Knowledge** in the left sidebar.

![Knowledge base list](screenshots/kb-list.png)
*Each knowledge base shows when it was created and how many chunks of content it contains*

---

## Creating a knowledge base

Switch to the **Add Knowledge** tab and choose a source type:

![Add knowledge source types](screenshots/kb-add-source-types.png)

| Source | What it does |
|--------|--------------|
| **Website URL** | Scrapes a web page and indexes its content |
| **Documents (PDF)** | Extracts answers directly from a PDF |
| **Table (CSV)** | Queries tabular data from a CSV file |
| **Questions & Answers (CSV)** | Imports ready-made Q&A pairs from a CSV file |

> Notion, Google Drive, SharePoint, and Confluence connectors are coming soon.

Click a source type, give it a **Name** and optional **Description**, then provide the URL or upload the file:

![Add knowledge source](screenshots/kb-add-url.png)

Click **Add Knowledge base** to create it. Each source you add this way creates its own knowledge base — a knowledge base and its source are a single unit, so if you want to combine several sources, create a new agent-facing knowledge base per source and attach the ones you need to your agent.

---

## Checking on a document

Click a knowledge base card in **My Knowledge** to open its details panel:

![Knowledge base details](screenshots/kb-detail-panel.png)

- **Document Info** — source type, last updated, file size.
- **Vectorisation status** — whether the content is **Processing…**, **Indexed** (ready for the AI to use), or **Failed**.
- **Usage Stats** — how many times this content has been retrieved during real conversations, and when it was last used.
- **Tags** — add your own tags to help organize your knowledge bases.

If content looks outdated or wasn't indexed correctly, click **Re-index Document** to reprocess it.

---

## Managing a knowledge base

Open the **⋯** menu on a knowledge base card to:

- **Edit** — rename it or update its description.
- **Delete** — permanently remove it and its content. This can't be undone, and any agent using it will no longer have that content to search.

---

## Connecting to an AI agent

A knowledge base has no effect until it's attached to an AI agent.

1. Open the agent's **Configuration** tab.
2. Under **Knowledge**, select your knowledge base from the dropdown.
3. Click **Save**.

The agent will now search that knowledge base when answering caller questions.

---

## Tips for good knowledge bases

- **Keep each source focused** — an agent can only attach one knowledge base at a time, so combine related content into a single source rather than spreading it across many.
- **Keep it up to date** — delete outdated knowledge bases and add fresh ones rather than letting stale content linger.
- **Test after changes** — use [Test Agent](ai-agents.md#testing-your-agent) after updating a knowledge base to verify the AI answers correctly.
