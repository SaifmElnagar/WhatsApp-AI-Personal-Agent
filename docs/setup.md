# Setup

This guide assumes a self-hosted n8n 2.x instance that WhatsApp can reach over HTTPS (a public domain or a tunnel).

## 1. Import the workflow

In n8n, go to Workflows, then Import from File, and pick `workflow/whatsapp-ai-agent.json`. The credentials in the file are empty placeholders, so every node that needs one will show a warning until you complete step 2.

## 2. Create the credentials

| Credential type | Used by |
|---|---|
| WhatsApp Trigger API (app ID and secret) | WhatsApp Trigger |
| WhatsApp API (access token and business account ID) | Every WhatsApp send and media node, Mark Read + Typing |
| OpenAI API | Chat model, transcription, image analysis, text to speech, all three embeddings nodes |
| Qdrant API (URL and API key) | Insert into Qdrant, knowledge_base, Save Attachments to Qdrant, and the HTTP nodes that talk to Qdrant |
| Gmail OAuth2 | All Gmail tools and Get Email + Attachments |
| Google Calendar OAuth2 | The five calendar tools |
| Google Sheets OAuth2 | The Sheets tools, Append Rows to Sheet, Update Rows in Sheet, both Sheet Tabs nodes |
| Google Drive OAuth2 | Find Google Sheet |
| SerpApi | Google search in SerpApi |

For the Google credentials, create one OAuth client in Google Cloud, enable the Gmail, Calendar, Sheets and Drive APIs, and add n8n's redirect URL (`https://<your-n8n>/rest/oauth2-credential/callback`). While the consent screen is in "Testing" mode, Google expires the sign-in after 7 days. Publish the app in Google Cloud to stop that.

## 3. Fill in the Config node

| Field | What to put |
|---|---|
| `OWNER_NAME` | Your first name. The agent uses it when talking about you. |
| `OWNER_NUMBERS` | Your WhatsApp number in international format, digits only. Separate several numbers with commas. |
| `QDRANT_URL` | Your Qdrant cluster URL, for example `https://xxxx.cloud.qdrant.io:6333`, or `http://localhost:6333`. |
| `QDRANT_COLLECTION` | Collection name. `whatsapp_knowledge_base` is fine. |

## 4. Pick your calendar

Open each calendar tool (Create, Get, Get many, Reschedule, Delete) and choose your calendar from the list. The file ships with a placeholder ID.

## 5. Check the sub-task tools

Read email attachments, Write rows to Google Sheet and Update rows in Google Sheet call back into this same workflow. Their workflow ID is set to `{{ $workflow.id }}`, so they follow the workflow after import. If your n8n version shows an error on that field, switch it to "From list" and pick this workflow.

## 6. Qdrant collection and indexes

The collection is created the first time a document is uploaded. Qdrant Cloud clusters run in strict mode, which rejects searches that filter on fields without a payload index. The **Ensure Payload Indexes** node creates keyword indexes on `metadata.scope`, `metadata.sender` and `metadata.file_name` after every upload, so you don't need to do anything by hand. If you use your own Qdrant, keep the same three indexes.

All embeddings nodes must use the same model (`text-embedding-3-small`, 1536 dimensions). Mixing models breaks search.

## 7. Connect WhatsApp

1. In the Meta developer dashboard, add the WhatsApp product to your app and note the phone number ID.
2. Publish the workflow in n8n. The WhatsApp Trigger registers its webhook with Meta when the workflow goes live.
3. Make sure the app is subscribed to the `messages` field.

## 8. Test

Send `/help` from an owner number. Then try a text question, a voice note, a PDF, and "what's on my calendar this week?". The Executions tab in n8n shows every run if something doesn't answer.

## Troubleshooting

- **The bot says "needs to be reconnected"**: a Google sign-in expired. Open the credential, disconnect, and sign in with Google again.
- **A document is stored but the agent can't find it**: check that the Qdrant payload indexes exist and that the collection uses 1536-dimension vectors.
- **Nothing happens at all**: open Executions. If there are no runs, the webhook isn't reaching n8n. If the runs stop at "Is Real Message?", WhatsApp is only sending status updates, which is expected for read receipts.
