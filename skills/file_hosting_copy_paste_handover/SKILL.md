# Hand over text the user will copy and paste

## Recognize a paste-ready handover

- Treat the handover as paste-ready when the user will paste the link, or instructions containing the link, into another agent, app or form, or when the user asks what to paste or asks for the link typed out.

- Treat progress, prompts and project state for another agent the same way, with or without a link. When work is blocked and another agent will continue it, prepare the complete paste ready block proactively in the first reply, with what is done, what remains, locked decisions and the exact next instruction, so the user never has to ask where the part to paste is.

- Send reference photos or files the receiving agent needs in the same handover, separately from the paste block, each labelled with its upload order relative to the paste. Asking afterwards whether the photos should also be sent means the first handover was incomplete.

## Send one copyable block

- Put the exact text to paste in one fenced code block, with the full link typed inside the block, and send that block as its own message bubble with nothing else in the bubble.

- Put one short line in the bubble before it saying to copy everything inside the box, and name the first and last words of the block when it is long, so the user can tell where the paste starts and ends.

- Keep bare links, markdown links and link cards out of this first reply, because a bare link can be pulled out of the typed text into a card and leave a gap in the sentence the user copies. The only attachments in the handover are the labelled reference files above, sent separately from the paste bubble.

- Put the expiry, who can open the link and any safety notes in the explanation bubble, never inside the paste block, unless the receiving agent needs the expiry to act in time.

## Recover when the block still cannot be copied

- Attach a plain text file holding the exact paste block when the user says the box cannot be copied, and tell the user to open it, select all and paste.

- Ask the user to confirm the paste landed, and treat the handover as unfinished until that confirmation or a result from the receiving side arrives.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer to send the file itself instead of a link, before the paste route, when it fits the channel limits and the receiving side can take an attachment, which removes the copy step entirely.
