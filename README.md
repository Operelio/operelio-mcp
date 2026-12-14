# Operelio MCP server

Operelio's MCP server lets an AI assistant such as Claude, ChatGPT or Claude Code run Operelio's cleaning tools on your files, read your trails and leads and, with your yes, push results to HubSpot, Salesforce or Pipedrive.

This is a hosted server. This repository holds its documentation and registry metadata, not its source code. Using it needs an Operelio account, and the Free plan works.

- Server URL: `https://operelio.com/api/mcp` (Streamable HTTP, sign in with OAuth)
- Full documentation: [operelio.com/developers/mcp-server](https://operelio.com/developers/mcp-server)
- Official MCP Registry: `com.operelio/operelio`

## What it does

Operelio is an AI RevOps agent for HubSpot, Salesforce and Pipedrive. Through the MCP server your assistant can read your trails, their runs and leads, your reps' calendars and the calls booked with them, your analytics and your activity. It can upload files and run Operelio's cleaning tools and your saved workflows on them, check addresses against Do Not Contact and ask Bridgeant, Operelio's own assistant. With your yes, it can pause and resume trails, change who is on a trail's teams, add to or remove from your Do Not Contact list, change a meeting type and push results to your CRM.

Each run returns a job and a download link, not the rows, so your assistant doesn't spend tokens reading every row of the result.

## Connect

There are two ways to connect. Sign in with your Operelio account, on every plan: your assistant opens Operelio's sign-in page, and there is no key to paste. Or, on Pro and Agency, send an API key instead.

### Claude

1. In Claude, open Customize and choose Connectors.
2. Click Add custom connector and paste `https://operelio.com/api/mcp` as the server's URL. Leave the other settings as they are, then click Add.
3. Click Connect on the Operelio connector and sign in to Operelio.

### ChatGPT

1. In ChatGPT, open Plugins, click the plus button and choose Add custom MCP server.
2. Enter Operelio as the name. Under Connection, paste `https://operelio.com/api/mcp`.
3. Set up authentication so you sign in to Operelio, confirm the risk warning, then click Create as a plugin.

Whether you can add your own MCP server depends on your ChatGPT plan and your workspace's settings.

### Claude Code

```
claude mcp add --transport http operelio https://operelio.com/api/mcp
```

Then type `/mcp` in Claude Code and follow the steps in your browser to sign in. On Pro and Agency you can send an API key instead: add `--header "Authorization: Bearer op_your_api_key_here"`.

## What it can do on your plan

| Plan | Through the MCP server |
|---|---|
| Free | The 15 free tools on files you upload, your jobs and their downloads, your activity, and your trails, their runs, leads and teams. 10 jobs over the last 30 days and files up to 2 MB. |
| Starter | Adds live trails to pause and resume, your forms, Do Not Contact, saved workflows and mappings, your CRM's users, your reps' booking pages, calendars and meeting types, trail pushes, Analytics and Bridgeant. Files up to 25 MB. |
| Pro and Agency | Everything above, and you can connect with an API key instead of a sign-in. |

Tools that change your trails, your Do Not Contact list, your meeting types or your CRM are marked, so your assistant asks you before it runs them. Operelio's own checks still apply on every call: your plan, your role, and for a key, its access.

## Tools

Read: `list_workspaces`, `get_job`, `list_trails`, `get_trail`, `list_trail_runs`, `get_run`, `list_leads`, `get_lead`, `get_routing`, `list_crm_owners`, `list_mappings`, `list_booking_links`, `list_rep_calendars`, `list_meeting_types`, `booked_calls_by_source`, `list_forms`, `list_workflows`, `read_analytics`, `list_activity`, `list_dnc_entries`, `check_dnc`, `list_crm_connections`, `get_push_status`, `get_download_link`.

Run and upload: `upload_file`, `start_upload`, `finish_upload`, `run_tool`, `run_workflow` (asks first), `ask_bridgeant`.

Change (each asks first): `pause_trail`, `resume_trail`, `set_team_members`, `update_meeting_type`, `add_dnc_entries`, `remove_dnc_entry`, `push_job_to_crm`, `confirm_bridgeant_action`.

The full list, with what each tool does, is at [operelio.com/developers/mcp-server](https://operelio.com/developers/mcp-server).

## Limits

Each sign-in or API key can make 60 requests a minute. For each person or key and each workspace there can also be 60 reads, 10 uploads and 10 job starts a minute. Past those, the server answers HTTP 429 with a Retry-After header, or the tool answers `rate_limited` with how many seconds to wait.

## Also from Operelio

- [Free browser extension](https://operelio.com/extension) for Chrome, Edge and Firefox: 13 spreadsheet tools in a side panel, no account needed.
- [API and webhooks](https://operelio.com/developers)
- [Privacy](https://operelio.com/privacy) and [security](https://operelio.com/security)

## Support

hello@operelio.com

Operelio Ltd, registered in England and Wales, company number 17343466.
