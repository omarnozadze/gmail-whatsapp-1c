# Setup and Testing

## Environment

You need a local n8n instance, a running WAHA instance with an active WhatsApp session, Gmail OAuth2 credentials, and a 1C OData integration account. If you are using the existing Windows and Docker setup, verify that `n8n-local` and `waha` are connected to the same `n8n-waha` Docker network.

```powershell
docker ps --format 'table {{.Names}}\t{{.Ports}}\t{{.Networks}}'
```

The n8n editor is typically available at `http://localhost:5678`, and the WAHA dashboard at `http://localhost:3000/dashboard/`. The containers communicate using their Docker names. If you still need to install either service, follow the [n8n Docker installation guide](https://docs.n8n.io/hosting/installation/docker/) and the [WAHA installation guide](https://waha.devlike.pro/docs/how-to/install/).

## n8n Configuration

Import the workflow using **Import from File**. The imported workflow is inactive. Configure it for your environment before publishing.

| Setting | Value |
| --- | --- |
| `Config → wahaUrl` | Use `http://waha:3000` on the shared Docker network, or enter a WAHA URL reachable from n8n. |
| `Config → session` | The WAHA session name. The default is `default`. |
| `Config → chatId` | The exact WAHA ID of the WhatsApp chat used for testing. |
| `Config → allowedVoters` | A comma-separated list of allowed WAHA voter IDs. Enter each full ID, including its `@c.us` or `@lid` suffix. Leave this field empty to allow votes without this additional restriction. |
| `Config → odataBase` | The base URL of your **test** 1C OData service, ending in `/odata/standard.odata` without a trailing slash. |
| `Config → docEntity` | The default is `Document_TMS_ЗапросыИзминенияЗаказов`. |
| `Gmail Trigger → Filters → Search` | Replace `sender@example.com` with the actual address that sends correction requests. Keep `subject:კორექტირება`. |

### Credentials

Create the credentials directly in n8n and assign them to the corresponding nodes.

| Connection | Credential | Nodes |
| --- | --- | --- |
| Gmail | Gmail OAuth2 for the mailbox that receives correction requests | `Gmail Trigger` |
| n8n → WAHA | Header Auth with `X-Api-Key` as the header name and the WAHA API key as its value | `Send Details`, `Send Poll`, `Send Confirmation` |
| WAHA → n8n | A separate Header Auth credential with `X-WAHA-Webhook-Token` as the header name and a new secret token as its value | `WAHA Webhook` |
| 1C | Basic Auth for an account with permission to read and update documents in the test database | `Find 1C Document`, `Save 1C Status`, `Verify 1C Status` |

For local Gmail OAuth, enable the Gmail API in Google Cloud and create a **Web application** OAuth client. Copy the redirect URL shown in the n8n credential dialog into **Authorized redirect URIs** in Google Cloud. A typical local URL is `http://localhost:5678/rest/oauth2-credential/callback`. Enter the Client ID and Client Secret in n8n, then complete Google authorization. [Gmail OAuth setup guide](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/)

### WAHA Webhook

Add a webhook in the WAHA session settings and subscribe only to `poll.vote`. On the shared Docker network, set the URL to `http://n8n-local:5678/webhook/waha-poll`. Under **Custom Headers**, add `X-WAHA-Webhook-Token` with the same value stored in the incoming webhook credential in n8n. If WAHA restarts the session while applying the change, wait until its status returns to `WORKING`. [WAHA webhook documentation](https://waha.devlike.pro/docs/how-to/events/)

## End-to-End Test

1. In the test 1C database, create a posted document with status `КУтверждению`. Verify that OData returns exactly one record for its document number.
2. If an existing workflow already uses the same webhook path, resolve that conflict before publishing the new workflow. Click **Publish** in the test workflow.
3. Send a new correction request from the address configured in the filter to the Gmail account connected through OAuth. The email must contain `ცვლილების მოთხოვნის ნომერი: <number>` and an HTML table with a `ნომენკლატურა` column. Preserve the leading zeros in the document number.
4. In n8n **Executions**, verify that the poll was sent and `Save Poll Mapping` ran successfully. Cast a vote in that new poll. The workflow stores the poll mapping in workflow static data when it runs through the published trigger.
5. In the vote execution, check `Save 1C Status`, `Verify 1C Status`, and `Send Confirmation`. In 1C, `Posted` should remain `true`. Test rejection on a separate document awaiting approval.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `Send Details` returns a connection error | Verify that WAHA is running and reachable from n8n. On the shared Docker network, use the `waha` service address. |
| `Send Details` returns `401` | Check the `X-Api-Key` credential. |
| A WhatsApp vote does not appear in n8n | Check that WAHA is subscribed to `poll.vote`, that the custom header matches the n8n credential, and that the workflow is published. The production webhook path is `/webhook/waha-poll`. |
| `Parse Vote` returns `unknown poll` | Vote in a new poll created by the published workflow. |
| The document number is not found in 1C | Verify the test database URL and the exact document number, including leading zeros. |
| The 1C update could not be verified | Check the outputs of `Save 1C Status` and `Verify 1C Status`, and confirm that the integration account has write permission. |

Switch the base URL and credentials to production 1C only after both approval and rejection have been verified in the test database.
