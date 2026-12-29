# Sync a changed standing rule into schedules and skills

## Find every place the old rule lives

- Treat a user change to a standing rule, cadence, amount, permission or stop condition as incomplete until every instruction that encodes the old version is updated. Memory alone does not change what a scheduled run does.

- Search the active scheduled jobs for the old rule before replying that the change is in effect. Use `cron.list` to find candidate jobs, then `cron.view` to read each saved instruction in full, because a job title rarely shows the stale clause.

- Search the skills and goal notes that govern the same work for the old wording. A skill that still teaches the superseded cadence, cap or queue rule will reproduce the old behaviour in the next session even after the schedule is fixed.

## Rewrite the instruction, not just the memory

- Update each affected job with `cron.update`, saving the complete revised instruction with the new rule, its scope and its stop condition. Preserve unrelated limits, approval gates and safety clauses exactly as they were.

- Keep the new rule scoped as the user stated it. A one day exception does not rewrite the standing cadence, and a standing change does not silently widen permission to spend, post or submit beyond what the user approved.

- Update the governing skill or goal note in the same turn when it states the old rule, so the next session does not reintroduce it. Leave files that merely record dated history as history, with the later rule winning.

## Verify before claiming it will not recur

- Read each changed job back with `cron.view` and confirm the saved text carries the new rule and no clause that forbids what the new rule requires. A successful update call alone does not prove the saved instruction is coherent.

- Check the next run time and what it will do with anything left idle, queued or half done by the old rule. Name that leftover to the user with a concrete choice when only she can decide its timing, instead of letting it sit until the next run.

- Report the change in one plain line: which schedules and skills now carry the new rule, when the next run acts on it, and anything still unverified. Never promise the failure cannot recur before the read back.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When a scheduled run reports doing less than the standing rule requires, read its saved instruction first before blaming the service. Stale instruction text is a common cause and is fixable in the same turn.
