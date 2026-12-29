# Mint from an unverified contract

## Separate verified facts from inferred calldata

- Label every unverified element as inferred until onchain evidence proves it, including the function name, each argument meaning and any deadline rule.

- Treat a selector that appears in no public registry as unconfirmed, and never present an inferred argument list as a verified ABI.

- Keep the verified facts apart from the guesses in your report, so the user can see exactly which part of the call is still unproven.

- Stop when a site banner, a lookup result and a preview disagree, and name the disagreement instead of picking the most convenient source.

## Prove the call pattern on chain

- Search recent onchain transactions to the same contract for successful calls with the same value and argument shape before you trust an inferred pattern.

- Compare the successful transactions with the failing previews argument by argument, and record where they match and where they differ.

- Treat a successful transaction from another wallet as proof of the call shape only, not as proof that the same call will pass from the current wallet.

- Verify the current wallet state separately, including whether it is an externally owned account, whether it holds any gate token and whether it has already used the relevant quota.

## Rule out one cause at a time

- Change one variable per test when a preview reverts, and record the result for that variable before you move to the next one.

- Rule out a deadline rule only after a full sweep of short and long deadlines has reverted, and rule it out in writing with the values you tried.

- Test a raw onchain call when you need to separate a real contract revert from a wallet preview artifact, and report which one the evidence shows.

- Stop repeating an identical reverting preview once the sweep shows no change, and switch to observation until a new fact appears.

## Run a guarded watch

- Set the watch to run only while the mint is genuinely possible, and define the exact pass condition before the watch starts.

- Execute only when a fresh preview passes and matches the agreed outcome exactly, including the token gain, the value sent and the absence of any allowance or authority change.

- Notify and wait when a passing preview differs in any way from the agreed outcome, and never execute a differing preview on the strength of an earlier approval.

- End the watch permanently after one verified mint, and say plainly when the watch is waiting on an external refill rather than on a fix you can make.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a verified route first when one exists, such as a verified contract, a site flow that the project documents or a direct call whose ABI the project publishes.

- Offer to pause the watch and check again after a stated external event, such as a project refill announcement or a new successful mint on chain, instead of polling an unchanged revert.

- Offer to verify the outcome from a transaction receipt and the resulting balance after any mint, rather than trusting a preview or a site banner.
