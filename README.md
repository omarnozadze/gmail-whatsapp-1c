# Gmail → WhatsApp → 1C

This n8n workflow reads 1C order correction requests from Gmail. It uses WAHA to send the request details and a WhatsApp poll. Each product appears on a separate line with its quantities. When a vote is received, n8n finds the corresponding document in the 1C test database and updates its status.

| WhatsApp choice | 1C `Статус` value |
| --- | --- |
| Approve | `Утвержден` |
| Reject | `Отклонен` |

To be eligible for an update, the document must have status `КУтверждению` and `Posted = true`. The workflow updates only the `Статус` field and then reads the document again. It sends a WhatsApp confirmation after verifying the new status and confirming that the document is still posted.

## Files

- `workflows/gmail-whatsapp-1c.json` — Importable n8n workflow.
- `CONFIGURATION.md` — Service configuration, credential setup, and test steps.
- `.gitignore` — Excludes local data, credential files, and local exports from Git.

## Setup

1. Download `workflows/gmail-whatsapp-1c.json` from this repository.
2. In your local n8n instance, choose **Import from File** and select the downloaded JSON.
3. Follow the [configuration guide](CONFIGURATION.md) to connect Gmail, WAHA, and the 1C test database. Enter real credentials directly in n8n and WAHA.

## Verification status

The workflow structure, product parsing, and approval and rejection logic were checked with sample data. An end-to-end run from Gmail through the 1C status update remains to be verified for this package.
