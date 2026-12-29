# Watch for total zero free mints and alert only while open

## Verify the candidate before you alert or connect

- Verify on the official project site or contract that the mint is still open, how much supply or how many free slots remain, the deadline, the per account and per wallet limits, and who is eligible, before you alert the user or propose connecting an account. A launch post alone does not prove anything is still mintable.

- Price the whole path, not the headline. Add the mint price, the claim fee, any fusion or upgrade fee, and the network fee and account rent the wallet pays, and state each part separately.

- Call a mint total zero only when the mint and the claim are both free. When the wallet still pays a network fee or rent, say that plainly and alert only when that amount is inside the tolerance the user stated. Never fold a paid claim into a free mint headline.

- Drop a candidate whose claim, fusion or cash out step costs money when the user set a total zero rule, and do not report it again unless that step becomes free. A free mint with a paid claim is a paid project wearing a free label.

- Check whether a market or pool actually exists before you quote a resale value, and say when liquidity is thin enough that the quoted price is not money the user can count on.

## Run the watch with honest coverage

- Sweep the sources the user named, such as X, the web, official project sites and onchain signals, and keep a seen list so each run reports only new candidates and rechecks known ones only when their cost or open status may have changed.

- Name the coverage you actually have. When direct X search is unavailable and only indexed web results reach X posts, say that gap plainly in the watch setup and when it changes, instead of claiming Twitter coverage the runs do not have. An unindexed launch can be missed, and the user should hear that from you before it happens, not after.

- Alert in the same run when a verified total zero mint is still open, with the remaining supply, deadline, limits, total cost breakdown and the one next step. Stay silent on runs with nothing new that passes the filter, unless the user asked for a report each run.

- Recheck open status and remaining supply at alert time, because a fast mint can sell out between the sweep that found it and the message that reports it.

## Enter a fast mint race prepared, never from zero

- Prepare before the open, or in parallel the minute a live candidate is forwarded, everything that does not need the mint itself. Ready the wallet for that chain with its address in hand, finish eligibility and any required repost or follow, connect the MCP server and read its tool list, map the approve or grant path, test the sign in the mint will need, and save the execution prompt and retry script. Wallet creation, login repair and MCP discovery done while supply runs are how a race is lost.

- Verify claim funding before you mint, not after. When the claim needs a network fee or account rent, or the claim link expires, confirm the claiming wallet already holds enough for every planned claim before the first mint. Never mint into expiring claim links from an empty wallet hoping funding arrives in time. Ask for the small funding, only inside the tolerance the user stated, or switch to a funded wallet first, and state the claim expiry with the ask. When that cost sits outside the tolerance, the candidate fails the total zero filter and the mint does not proceed.

- Retry through a script or the API at a sub second interval, as fast as the service tolerates, and stop on a rate limit, lock or refusal instead of pushing through it. Browser clicking alone is the fallback, never the plan, because a refresh and click cycle measured in seconds loses to a queue that fills in minutes. Keep the poller on the approve or grant step so a freed slot is taken the moment it opens.

- Open the fallback path in the first minute it is needed, in parallel with your own attempts. When sign in through your browser is blocked, the site returns server errors, or an MCP token only the user can create is required, hand the user the exact phone steps or token request at once while supply remains, not after an hour of retries. Name the remaining supply and capacity in that handover so the urgency is real.

- Decode a QR code or link in a screenshot the user forwards before any other work on it, with the decoder already installed, and send the plain link back in seconds. An invite or mint window can expire while a decoder is being found.

- Never promise the mint is secured or safe before proof. Report the minted and queued counts, the remaining supply and what is blocking, and claim success only from the transaction, grant or account state that proves it.

## Act only on the user's word

- Connect an account, link a wallet or mint only after the user approves that project, and confirm the chain, wallet and amount in that approval. A watch authorization is never a mint authorization.

- Stop and report plainly when the free slots are gone, the price moved above zero, or a step asks for payment the filter excludes, instead of completing a paid step to save the slot.

- Verify the outcome from the transaction or account state after any approved mint, and report what actually landed rather than what the site banner promised.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a candidate the user forwarded herself as a checked exception when it sits outside the filter, with its real total cost stated first, instead of silently widening the watch filter for later runs.

- Offer to recheck a known candidate near a stated premint or claim date when its contract is still empty or its free window has not opened yet, rather than alerting on it early.
