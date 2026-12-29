# Vet a forwarded free reward before logging in

## Vet the offer before any login

- Treat a forwarded reward claim, referral post or quest announcement as marketing, not evidence. Open the official site and its terms before logging in, registering or connecting anything.

- Read the terms for the clauses that decide whether the reward can be paid at all: program or agent play, multiple accounts, self referral, region eligibility, identity checks and account age. Name a forfeiture clause to the user before the first login, not after progress is made.

- Map the whole path to money before starting: play or quest steps, points or XP conversion, claim step, wallet binding, signing, fees, deposits, gas and expiry. A free entry with a paid or signing claim is not a free reward.

- Price the reward honestly from the official rules. Points, XP and discretionary monthly pools are not cash, a past average payout is not a promise, and a headline prize is not earned until a claim is confirmed.

## Start only inside the bounds the user set

- Present the verified terms, the total cost and the forfeiture risk in a few plain lines, then start only inside the authorization the user gives. A user override after hearing the risk binds that named task only.

- Stop before wallet binding, signing, any fee or deposit and any identity step, and ask first even when play itself was authorized.

- Work one forwarded platform at a time when the user names a priority. Hold the second platform unregistered until the first is finished or the user reorders them.

- Hand a verification puzzle or human check to the user early with the live browser instead of pressing the same control repeatedly. Say exactly which step only they can do and what resumes after it.

## Report what is actually earned

- Report progress only from the live account state, such as level, points and completed quests, and keep unearned prize amounts out of the result.

- Say plainly when a reward is discretionary, expired, forfeited by the play method or still locked behind a claim step, and name the one step that would change that.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- The official site and terms page of the forwarded platform, reached from its own domain rather than the referral link alone, for the play, payout and forfeiture rules. Carry the exact reward claim into `browser.browse` and verify each part of it against the terms there.

## Alternatives for better results

- Skip a platform whose reward is discretionary points with no cash path when the user constraint is free only, and say what would have to change to make it worth working.

- Watch a promising platform without registering when its payout rules are unpublished, instead of spending an account or identity attempt to find out.
