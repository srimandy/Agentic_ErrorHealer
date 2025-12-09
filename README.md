# Agentic_ErrorHealer
Agentic ErrorLog Healing Automation with HITL (Human In The Loop)
Intent of this use case is for the Agent to read error log files as input.
Look for the identified errors in KEDB (Known Errors Data Base), for known fixes.
Prioritize / Rank the Errors based on the severity.
Display the available fixes for each Error to a Human, Human to decide wether to execute the fix or do nothing.
If Human decides not to execute the automated fix, Ask Human the reason and store it.
If its a new error identified, store in the KEDB.
