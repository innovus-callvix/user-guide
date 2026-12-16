# Administration

Workspace-level settings for owners and admins, under **Settings → Workspace**.

---

## Roles

| Role | What they can do |
|------|-----------------|
| **Owner** | Full access — billing, subscriptions, number purchases, cancellations. One owner per workspace. |
| **Admin** | Manage agents, numbers, settings, and teams. Cannot manage billing. |
| **Member** | Make calls, send SMS, manage contacts. Cannot change workspace settings. |

## Team members

Go to **Agents** (owner/admin only) to invite members — individually or in bulk — and track pending invitations until they're accepted or cancelled. Changing a role or removing a member takes effect immediately; their call and message history stays in the workspace.

## Groups

**Groups** (`Settings → Teams`) organize members into departments. Assign a group to a number's routing or IVR to ring everyone in it at once — see [Calling](calling.md).

---

## General settings

- **Workspace details & branding**
- **Regional settings** — timezone, date format, language
- **Security** — require MFA for the workspace
- **Data retention** — how long call recordings and transcripts are kept
- **Danger zone** (owner only)

## Billing

- Current plan and usage
- Invoices and payment methods
- Usage logs
- **Credit request** and **call packs**
- Cancel plan

> Only the workspace **Owner** can make billing changes.

## Developer & API

Go to **Settings → Developer & API** to manage:

- **API keys** for server-to-server access (see [API docs](https://docs.callvix.com/api))
- **Webhooks** — receive events at your own endpoint:

| Event | Fires when |
|---|---|
| `call.ringing` | An inbound call starts ringing |
| `call.completed` | A call ends (either direction) |
| `call.recording.completed` | A recording is saved after a call |
| `call.transcript.completed` | A transcript is ready |
| `call.data_extracted` | An AI agent extracts fields from a call |
| `message.received` | Inbound SMS/MMS received |
| `message.delivered` | Outbound message delivered |

## Compliance

Carrier/SMS registration is managed separately under **Trust Hub** — see [Carrier Registration](carrier-registration.md).
