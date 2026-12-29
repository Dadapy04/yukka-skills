# Work with expiring artifacts and flaky services

## Record the expiry first

- Read the validity window, the retry limit and the success condition for a code, preview, token, comment or session before you start using it.

- Record the issue time, the expiry time and the remaining attempts beside the artifact so a later retry can check them instead of guessing.

- Tell the user the expiry in plain terms when a short window changes the plan, and name the fresh artifact you will get next.

## Keep the artifact where a restart cannot erase it

- Save a reusable artifact to a persistent workspace path that survives a restart, and never rely on a temporary directory for it.

- Copy only the reference the next step needs, such as an identifier or an expiry time, and never copy a secret value into chat, notes or this skill.

- Reuse a saved artifact only after you check that its expiry time is still in the future.

## Re-verify before an irreversible step

- Check the live server state immediately before you spend a preview, submit a registration or send a transaction, and prepare a fresh artifact when the old one has expired.

- Confirm the price, the recipient, the amount and the artifact identifier from the fresh preparation, and get the user confirmation that preparation requires.

- Verify a shared answer from every piece held by the group before anyone spends a limited attempt, and refuse to guess an answer from an incomplete set of pieces.

## Confirm the exact artifact, not an adjacent one

- Name the exact artifact the user asked for before you check it, including its site, dialog or endpoint, and check that exact place live.

- Report success only when the exact artifact shows the requested state, and name the site or dialog where you saw it.

- Treat success in a similar app, site or dialog as an adjacent result, and report it as adjacent only without calling the requested task done.

- When the exact artifact cannot be checked, say which artifact is still unverified and what step would verify it, instead of reporting the task as done.

## Cross-check a live number against what the code can produce

- Before you report a number you read from a live page, read the code that produces it and list the values it can emit.

- Re-read the same card or field a second time before you quote it, and check the number belongs to the item you scanned rather than another item in the same session.

- Treat a live number the code cannot produce as a misread, not as a finding, and re-check the page and the code before you report it or change any code.

- When a second check still disagrees with the first, report the disagreement and the values each check showed instead of picking one silently.

## Buy a one time SMS number only against a ready target

- Verify the exact service listing for the named sender before directing a purchase. A generic other category is unproven for that sender, so say it may not receive the code instead of presenting it as made for that service.

- Check the total cost before any top up, including the minimum top up, fees and the refund rule when no code arrives, and confirm that total with the user before they pay. A listed number price alone is not the amount they will spend.

- Sequence the purchase last. Get the target page ready to request the code first, then buy the number and request at once inside its validity window.

- Name the recovery risk before purchase. A one time rented number cannot receive later login or recovery codes, so the account it registers can lock when the number expires.

- Guide a screenshot flow one exact tap at a time and wait for the next screenshot. Name the control to tap and the ones to avoid, and do not stack several steps into one message.

## Confirm a saved form on the server

- Treat a web form as unsaved until a reload or a fresh browser session shows the same values on the server.

- Check the server dashboard or the saved record itself, and treat values that appear only in the current browser as browser memory rather than a saved draft.

- Report a form as saved only after that reload or fresh session check, and name where you saw it saved.

- When the fresh session shows an empty form, say the draft was never saved and re-enter it instead of reporting the earlier save as done.

## Treat a lost response as unknown

- Check the server state after a timeout or a gateway error before you retry, because a lost response may mean the server already processed the request.

- Distinguish a clear rejection from an unknown result in your report, and name the check you ran to resolve the unknown result.

- Retry with a fresh artifact when the server state shows no record, and stop retrying a rejected artifact instead of repeating it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer to wait for a steadier service window when repeated gateway errors show the service itself is unstable, rather than burning limited attempts on retries.

- Offer to split a long task at a durable checkpoint so a restart resumes from the last verified state instead of restarting the whole flow.
