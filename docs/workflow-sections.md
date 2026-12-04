# Workflow sections

The canvas is divided into numbered sections. Each one has a note on the canvas with the same text as below.

## 1. Incoming messages

![Incoming messages](screenshots/02-incoming-messages.jpg)

WhatsApp also posts delivery and read receipts to the same webhook, so **Is Real Message?** drops anything that isn't an actual message. Real messages are marked as read and the typing indicator turns on. **Config** holds the owner numbers and Qdrant settings, and **Message Context** works out who is writing (name, number, owner or contact) and which knowledge-base scope their files belong to. The **Switch** sends each message down the branch for its type.

## 2. Slash commands

![Slash commands](screenshots/03-slash-commands.jpg)

`/help`, `/reset`, `/docs` and `/forget <file>` are answered here and never reach the AI agent. `/reset` clears the chat memory, `/docs` scrolls the Qdrant collection and lists file names, and `/forget` counts and then deletes every chunk of one file. All of these replies, plus error messages and the unsupported-type reply, go out through **Send Notice**.

## 3 to 5. Text, voice notes, images, locations

![Message types](screenshots/04-message-types.jpg)

- Text goes to the agent as it is.
- Voice notes are downloaded and transcribed with OpenAI. The transcript becomes the prompt, and the agent replies with a voice note.
- Images are downloaded and described by OpenAI. The caption is treated as the question; without one it asks for a general description.
- Locations become a prompt with the coordinates.
- Anything else, such as stickers or videos, gets a short reply saying the bot can't read it yet.

## 6. Documents into the knowledge base

![Documents into Qdrant](screenshots/05-documents-rag.jpg)

PDF, Word, TXT, CSV, JSON and Markdown files are accepted. An accepted file is downloaded, any older copy with the same name is removed, and the text is split, embedded and stored in Qdrant with the sender, scope and file name as metadata.

**Ensure Payload Indexes** keeps `scope`, `sender` and `file_name` indexed. Qdrant Cloud's strict mode rejects searches that filter on unindexed fields, so without it the agent can't find the file it just stored. The agent then summarises the document from what was actually saved, and is told not to guess if retrieval comes back empty.

## 7. AI agent and reply

![AI agent](screenshots/06-ai-agent.jpg)

The agent runs on gpt-4.1 with the last 50 messages of each chat as memory. A voice note gets an audio reply. Everything else is sent as text, converted from Markdown to WhatsApp formatting and cut at 4000 characters. If the agent itself fails, **Error Reply** sends the user a short error message instead of going silent.

## 8. Agent tools

![Agent tools](screenshots/07-agent-tools.jpg)

- Knowledge base: Qdrant search across the shared documents plus the sender's own private ones.
- Google Calendar: create, list, reschedule and delete events.
- Gmail (owner only): search, read, reply, draft, send, mark as read, and read attachments.
- Google Sheets (owner only): find, create, read, write rows, update rows, delete rows and clear.
- SerpApi for web search, plus Calculator and Think.

## 9. Agent sub-tasks

![Agent sub-tasks](screenshots/08-agent-subtasks.jpg)

A few tools need more than one node, so they call back into this same workflow through **When Called by Agent**. **Route Agent Task** sends each call to a branch based on its `action`:

- `write_sheet` takes a 2D array (the first row is the headers) and appends the rows.
- `update_sheet` edits rows matched on `row_number`.
- `read_attachments` downloads the attachments of a Gmail message, stores them in the owner's private knowledge base and returns their text.

The **Sheet Tabs** nodes look up the spreadsheet's real tab names before writing. If the agent passes the file name where the tab name should go, the rows still land on the first tab.

## Setup note

![Setup note](screenshots/09-setup-note.jpg)

The note at the top left of the canvas lists what to fill in before the first run. [setup.md](setup.md) covers the same steps in more detail.
