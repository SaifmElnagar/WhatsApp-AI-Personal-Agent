# WhatsApp AI Personal Agent

A personal assistant that lives in WhatsApp. You can text it, send it a voice note, a photo, a document or a location, and it answers in the same chat. Behind it is a single n8n workflow with an OpenAI agent that can search a Qdrant knowledge base, manage Google Calendar, work in Gmail and Google Sheets, and search the web.

Everything runs in one workflow. The few jobs that need their own logic (writing rows to a sheet, reading email attachments) call back into the same workflow instead of living in separate ones.

![Workflow overview](docs/screenshots/01-workflow-overview.jpg)

## What it can do

| Input | What happens |
|---|---|
| Text | Goes straight to the agent. |
| Voice note | Transcribed with OpenAI, answered by the agent, and sent back as a voice note. |
| Image | Described by OpenAI vision. The caption is treated as the question. |
| Document (PDF, Word, TXT, CSV, JSON, Markdown) | Split into chunks, embedded and stored in Qdrant, then summarised. You can ask about it later. |
| Location | Turned into a prompt with the coordinates. |
| Anything else (stickers, video) | A short reply saying it isn't supported yet. |

The agent has these tools:

- **Knowledge base (Qdrant)**: searches the documents people have sent. Files from the owner are shared with everyone, while files from anyone else stay private to that person.
- **Google Calendar**: create, list, reschedule and delete events.
- **Gmail** (owner only): search, read, reply, draft, send and mark as read. It can also read an email's attachments and add them to the knowledge base. There is no delete tool.
- **Google Sheets** (owner only): find a sheet by name, create one, read it, append rows, update rows, delete rows and clear it.
- **SerpApi** web search, a calculator, and a "think" tool for multi-step requests.

It replies in the language you write in (Arabic and Egyptian dialect included), uses WhatsApp formatting, marks messages as read and shows the typing indicator while it works.

## Slash commands

These are handled before the agent sees the message, so they are instant and cost nothing.

| Command | Effect |
|---|---|
| `/help` | Shows what the bot can do. |
| `/reset` | Clears the chat memory for this conversation. |
| `/docs` | Lists the files in the knowledge base that you can see. |
| `/forget <file name>` | Deletes every chunk of that file from Qdrant. |

## Screenshots

<table>
  <tr>
    <td><img src="docs/screenshots/chat-help.png" alt="/help reply"></td>
    <td><img src="docs/screenshots/chat-documents.png" alt="Document upload and question"></td>
  </tr>
  <tr>
    <td align="center">/help</td>
    <td align="center">A document is learned, summarised and answered from</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/chat-sheets.png" alt="Google Sheets"></td>
    <td><img src="docs/screenshots/chat-calendar.png" alt="Google Calendar"></td>
  </tr>
  <tr>
    <td align="center">Adding and reading rows in a Google Sheet</td>
    <td align="center">Booking and checking a calendar event</td>
  </tr>
</table>

## How the workflow is laid out

The canvas is split into numbered sections, each with a note explaining it. A closer look at every section is in [docs/workflow-sections.md](docs/workflow-sections.md).

```mermaid
flowchart LR
    A[WhatsApp Trigger] --> B{Real message?}
    B --> C[Mark read + typing]
    B --> D[Config + Message Context]
    D --> E{Message type}
    E -->|text| F[Command Router]
    F -->|/help /reset /docs /forget| N[Send Notice]
    F -->|anything else| G[AI Agent]
    E -->|voice| H[Transcribe] --> G
    E -->|image| I[Analyze image] --> G
    E -->|document| J[Store in Qdrant] --> G
    E -->|location| G
    E -->|other| N
    G --> K{Was it a voice note?}
    K -->|yes| L[Text to speech] --> M[Send audio]
    K -->|no| O[Send text]
    G -. tools .-> T[Qdrant / Calendar / Gmail / Sheets / SerpApi]
    T -. sub-tasks .-> S[When Called by Agent]
```

## Tech stack

- [n8n](https://n8n.io) 2.x, self-hosted
- WhatsApp Business Cloud API (Meta)
- OpenAI: gpt-4.1 for the agent, gpt-4.1-mini for image analysis, Whisper for transcription, TTS for voice replies, `text-embedding-3-small` for embeddings
- [Qdrant](https://qdrant.tech) Cloud as the vector store
- Google Calendar, Gmail, Google Sheets and Google Drive through OAuth
- SerpApi for web search

## Getting started

1. Import [`workflow/whatsapp-ai-agent.json`](workflow/whatsapp-ai-agent.json) into n8n (Workflows, then Import from File).
2. Create the credentials listed in [docs/setup.md](docs/setup.md) and select them on the nodes that need them.
3. Open the **Config** node and set your name, your WhatsApp number and your Qdrant URL.
4. Set your Google Calendar on the five calendar tool nodes.
5. Publish the workflow and send `/help` to your WhatsApp business number.

The full walkthrough, including the Qdrant payload indexes and the WhatsApp webhook, is in [docs/setup.md](docs/setup.md).

## Privacy model

- The numbers listed in Config are treated as the owner. Anyone else can chat, search the knowledge base, see free/busy times, and book or change their own appointments. They never see the titles or guests of other events.
- Documents from the owner go into a shared scope. Documents from anyone else are tagged with their number and only show up in their own searches.
- The system prompt restricts Gmail and Sheets to the owner, and the agent confirms with the owner before it sends or replies to an email.

## Known limitations

- Chat memory is n8n's in-memory window (the last 50 messages per chat). Restarting n8n clears it.
- Excel attachments are not read. Reading the same email's attachments twice stores them twice.
- Booking an event does not invite guests by email.
- Google OAuth sign-ins expire after 7 days while the Google Cloud app is in "Testing" mode. Publishing the app in Google Cloud avoids that.

## Repository layout

```
workflow/whatsapp-ai-agent.json   The n8n workflow, with credentials and personal data removed
docs/setup.md                     Step-by-step setup
docs/workflow-sections.md         What each part of the canvas does
docs/screenshots/                 Canvas and chat screenshots
```

## License

[MIT](LICENSE)
