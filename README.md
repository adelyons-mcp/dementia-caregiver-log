# Dementia Caregiver Log: Gemini CLI extension

Ask about the week, patterns by time of day, and a summary of the care log to bring to an appointment.

Ask Gemini CLI about your own [Dementia Caregiver Log](https://mcp.adelyons.com/anchorly) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/dementia-caregiver-log
```

## Connect

1. In the Dementia Caregiver Log app, open **Settings → Connect an AI assistant** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth anchorly`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `period_summary`, `moments_by_time_of_day`, `last_time`, `search_log`, `visit_summary`, `log_moment`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/anchorly/mcp`.
Step-by-step setup: https://mcp.adelyons.com/anchorly#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
