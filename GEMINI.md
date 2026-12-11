# Dementia Caregiver Log

The `anchorly` MCP server (https://mcp.adelyons.com/anchorly/mcp) reads the user's own Dementia Caregiver Log data, read-only:
Ask about the week, patterns by time of day, and a summary of the care log to bring to an appointment.
Use its tools (`period_summary`, `moments_by_time_of_day`, `last_time`, `search_log`, `visit_summary`, `log_moment`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Dementia Caregiver Log app (Settings → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/anchorly.
