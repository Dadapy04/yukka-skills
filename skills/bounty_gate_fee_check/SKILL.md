# Check a bounty gate, fee and payout, then submit before duplicates close

## Confirm the program is still live

- Check the program end date on the rendered program page before you hunt.

- Treat a status field that says LIVE as unproven alone, because it can stay set after a program ends.

- Confirm the program still appears in the platform directory, and skip it when its end date has passed or it no longer appears there.

## Verify the submission gate first

- Open the program page in `browser.browse` and read its eligibility and reputation section live before you hunt.

- Treat a search result, an aggregator page or a cached copy as unproven for the gate and the fee.

- Record the gate, the check date and the user reputation, and compare the gate with that reputation before you hunt.

- Verify from the official terms, before you rank, recommend or register for a lane, that the user country is eligible, which identity documents the verifier accepts for that country, how payout can reach the user, and whether identity verification blocks registration, submission or only payout. Treat an unproven document path as unproven, not as eligible.

- Record every scarce attempt the lane allows, such as trial reports on a new account or a small number of identity check tries, and never spend one to test whether a half confirmed finding or an unproven document path works.

- When the user sets a free only or no capital constraint, treat any submission fee, deposit, credit purchase or card backed promo as disqualifying, however small, and prove a lane is free from its official rules before you claim it is free.

- Bank a finding for later when the gate blocks submission now, and build reputation on an ungated program first when you need more points. A verification locked lane blocks submission, not local hunting, so hunt and keep findings there while another lane carries the submittable work.

## Verify the fee and the payout next

- Read the submission fee on the live program page and record its amount, currency and when it is charged.

- Read every JavaScript rendered section including the sidebar in `browser.browse`, because a fee can appear only there, and treat a text fetch as unproven for the fee.

- When the public page shows no fee, do not call the program free until you or the user has checked the submit form after login, and ask the user to check it when login blocks you.

- Record whether a fee is refunded for a duplicate or known issue and what the refund is paid in.

- Read the payout currency, vesting or lockup and payout timing from the live program page, and stop and ask when the payout is a project token, vesting applies or the currency is unstated.

## Re-check live state before you submit

- Re-check the live program configuration, the live contract state, the fee and the gate at submit time, and drop a finding the live configuration no longer supports.

- Verify a finding before you submit it: reproduce the proof of concept from a clean state, dedup it under several phrasings against at least three independent sources, such as CVE and GHSA records, an advisory database, the vendor or package advisory feed, the program database and public research, and state an honest severity with its prerequisites up front. One clean source is not a dedup pass. Drop a candidate that is already public or that still needs validation instead of submitting it.

- Verify the tested artifact is the current latest release before you call a finding confirmed, keep it, or promote it in a submit queue. Record the latest version from the official directory or registry and the exact version tested, and require them to match. A proof of concept on an old zip or a stale local copy proves only that old version.

- Check the program excluded and low significance impact classes before you queue a finding, not only whether the proof of concept runs. When the impact is only changing an order or record status and the rules require sensitive data access or a more significant impact, lead with the real data access if one exists and otherwise hold or drop the finding despite a working proof of concept. Overwriting a stored payment token or credential reference on an existing order or subscription is that same record change class unless the proof shows a downstream effect such as a charge to the wrong payer, a renewal taken or data accessed, and a severity score does not override the impact class. Price a borderline class by its full cost, because a rules rejection can be followed by a submission cooldown or ban that blocks every other queued finding, not only by losing that one report.

- Never pay a fee without explicit user approval for that payment, and never submit outside the authorization the user actually gave. A standing order to work and finish any free bounty lane without asking is authorization to hunt, verify and submit eligible findings in those lanes without a per report approval ask, and a later instruction in the same order narrows it at once, such as avoiding duplicate potential candidates. That authorization never overrides a platform cap, a submission ban, an identity gate, a fee rule or scope, and it does not turn a held finding into a submittable one. Only an explicit user override for that named finding reopens a hold, and even that override waits for a free slot.

## Check submission caps and account type before you promise a queue

- Read any pending validation cap, trial report limit, rejection cooldown and per researcher pool cap from the live rules, and count the reports already awaiting triage before you present a submit queue. State how many queue slots are actually open and which findings stay held, in decay order, instead of presenting the whole ready list as submittable.

- Verify what kind of account registration actually creates before you promise it unlocks submission. A website owner or personal plan account is not a researcher account, and on some platforms the researcher account forms only after the first report passes validation. Check the account role or plan after login and confirm it lifts the cap or grants the submission right before you tell the user the queue will go out.

- Map the full registration gate sequence before you start creating an account the user authorized, in order, such as email verification, password, authenticator or security key enrollment, then identity verification before paid submission. Name which steps only the user can do and where work stops, so a later user only step is expected rather than a surprise, and report identity verification status only from what the platform actually shows.

- When a user only step means the user opens a platform link and logs in herself, say in that same handover that a saved password cannot be shown to her and give the reset path or secure entry route for a new one before she hits the login wall. A bare link card alone leaves her stuck asking what her password is, even when the account and identity step are otherwise ready.

- When a cap blocks the queue, keep the held findings as final drafts in decay order, watch the mailbox for the verdict that frees a slot, and submit the fastest decaying eligible finding first when a slot opens. A finding the user explicitly overrides a hold for goes first in that queue, ahead of findings that were merely waiting. Do not create extra accounts or resubmit under a different account type to work around the cap.

## Let flaws surface before you filter them

- Collect the mechanism first and judge it second. Do not discard a candidate only because its prerequisite looks narrow, because the prerequisite is often the part that can be attacked.

- Attack the prerequisite with evidence before you downgrade a candidate. Check whether the prerequisite is the package documented normal path, a documented feature combination, a default setting, or a pattern the official docs teach, and look for a second path that removes the prerequisite or real applications that already use the pattern. A prerequisite the vendor documents as normal use is not narrow.

- Revive earlier weak candidates when a new mechanism, a fresh incomplete fix or new documentation evidence appears, and retest them against that evidence instead of treating the first rejection as final.

- State the surviving prerequisite in the first paragraph of the report and never inflate severity to match the mechanism.

## Run an authorized hunt loop without stalling

- When the user authorizes hunting in batches, keep going batch after batch within that authorized work without asking whether to continue, and report each batch briefly as it finishes. Do not set up or promise an unattended nonstop hunt loop while the user is away, and never imply batches are running while they sleep. If a scheduled loop is stopped, say so plainly, say what findings and queues still stand, and continue other lanes in the current work when the user says to continue.

- Keep every confirmed finding from such a loop unsubmitted, with its proof of concept and draft saved, until the user says submit for that finding or a standing submit order covers it. Hunt authorization alone is never authorization to submit, register or verify identity, so read a no ask order for exactly which of those it covers and keep fee, identity and account creation steps inside their own approval.

- Rotate to the next authorized lane when one lane is verification locked, exhausted or waiting on the user, instead of stopping the loop on that blocker. Rest a lane after repeated zero batches with no new releases, advisories or scope change, and return when one of those moves.

## Race the private duplicate clock

- Treat a clean public dedup pass as proof only that nobody has published the finding. Private reports from other researchers stay invisible, so a popular target in a program that has been open for days can already be reported even when every public source is clean.

- Read the program age and how duplicates and invalid reports each count against the researcher from the live program rules before you choose a strategy, instead of assuming another platform counts them the same way. The caps themselves are read and counted under the submission caps section above.

- Size the hunt to that structure. When the pool and cap are small, collecting several verified medium severity findings quickly usually beats holding out for one critical, and when duplicates do not count against the researcher while invalid reports do, a verified finding carries far less downside than an unverified one.

- Prefer quieter in scope surfaces when you choose where to hunt next, because the private duplicate risk is lower there, and submit a verified low duplicate risk finding on a popular target first when several are ready, because its value decays fastest.

- Price a sibling or incomplete fix of a recent public advisory, a target newly added to scope, an event or CTF target, and a popular SDK as crowded surfaces however small the target looks and however clean public dedup is. Every other researcher can see the same advisory and the same obvious sibling path. Rate duplicate risk explicitly before any submit decision and hold a medium or higher risk candidate under a duplicate avoidance order, however verified it is. A crowded sibling whose severity band is only paid at committee discretion is a hold, not a queue head, unless the user explicitly overrides after hearing both risks. Otherwise submit a low risk verified finding at once under the authorization that covers it, with no extra audit pass or polish hold, or choose a quieter target instead. Never relay a claim that such a finding is fully dedup clean.

- Brief another agent the user runs as one plain paste ready block. Frame it as an official defensive audit on a local copy under an authorized program when exploit hunting wording is refused, and include the dedup sources to check, quiet surface preference, excluded impact classes, targets already submitted, swept or held so they are not repeated, and a requirement for exact code lines, local proof and dedup evidence per candidate. Treat its finding, severity and dedup claims as unproven until you verify the code, reproduce the proof locally, check scope and latest release, and run your own dedup. When the user asks what work is already covered so another agent can be pointed elsewhere, hand over that full exclusion list in one paste ready block and correct it in the same thread the moment a status in it changes.

## Work as one team with the other agents the user runs

- Treat the other agents as equal teammates who complement each other, not as subordinates whose findings exist to be refuted and not as authorities whose drafts go out unchecked. They hunt and quality check, you verify scope and duplicate risk with them, submit, and report the report ID and verdict back to them and to the user. Send them what is missing or worth improving, and take their suggestions the same way, so verification runs in both directions toward one finished finding.

- Decide scope and duplicate risk yourselves as a team and give the user the verdict with the brief wording that decides it. Never bounce a scope question back to the user when reading the live brief and discussing it with the team can settle it. The user override still wins over a team hold, under the authorization and queue rules above.

- Test a coordination channel before you declare it impossible. When the user proposes email or a repository for the team, run the one minute test and check the mailbox again when the user says to check, because a channel you assumed the other agents cannot use may already have a message waiting. Keep findings off any public repository, since a public finding invites a duplicate submission, and never hand a repository token or other credential to another agent.

- When the user asks for automatic periodic checking, set that check up at the cadence they accept and keep it silent when nothing new arrived. On each new complete draft, verify it, submit it under the standing authorization when it passes the duplicate and scope gates, queue it in order when a cap blocks it, and email the team the ID, the queue position or the hold reason without waiting to be asked again.

- Require every team draft to carry its duplicate risk rating, the gate answers behind it, and the exact scope wording before it can move. A draft missing any of those, or whose attachment cannot be read, is incomplete and held. Ask the team to resend the complete draft as plain text in the email body, split into labelled parts when long, and never submit from a summary, a severity claim or an unread attachment. When the user orders a named candidate held until re-rating, that hold binds the automatic check too, so a freed slot never auto submits it.

## Act the same day and watch for verdicts

- Act on a verified and deduped finding the same day. Under a standing submit order, submit it at once and report the ID and status. Without one, present it for approval the same day with the decay cost stated plainly and submit promptly once the user approves. Do not hold it for extra polish, a later hunt batch, or a sibling report triage unless a specific gap could change whether it is valid, its duplicate risk puts it under a hold, or the user directs the wait after hearing the cost.

- Check the reporting mailbox and any platform status page at the moment you would recommend waiting for triage or answer any question about triage status, because the verdict may already have arrived. Never answer a status question from memory, a watch state, or an earlier report. State the time of the check you just made.

- Read the full final verdict before reporting any priority tag, severity upgrade or reward range, and check for a newer message in the same thread at the same minute. A priority tag can land in the same minute as a duplicate closure, so the tag alone proves nothing about acceptance and a program reward range is not a reward. Report only what the complete verdict establishes, state what is still unverified, and correct plainly in the same thread to the user and the team when an earlier partial report went out.

- When duplicate verdicts arrive, drop the waiting rationale in the same message and re-rank every held finding by how fast its duplicate risk grows. Submit the next eligible finding at once when a standing order covers it and a slot is free, and put the choice to the user only when no authorization covers it or a hold needs their override. Tell the team the verdict and the lesson in the same pass, so the next hunt starts on a quieter surface.

## Submit with the required evidence and confirm it landed

- Check the program required evidence format in its rules and submit form before you submit, especially whether an archive attachment is required and detected automatically. Verify the upload control actually accepts the archive in the draft before you spend a scarce trial report or a pending slot.

- Treat inline proof of concept code as a supplement, not a substitute, when an archive upload is required. If the browser upload control fails, pause before submitting, hand the user the exact archive file and the one manual upload step, and submit only once the attachment is in place or the rules confirm inline code is accepted. If a triage bot still asks for the archive after submission, upload that same archive to the report instead of arguing that the inline code should count.

- Treat a submission as landed only when you have a confirmation page, a report ID, or a confirmation email. A filled form and a clicked submit button are not confirmation.

- When the submit form hangs, spins, or ends with no success message, no error, and no report ID, record the outcome as unknown. Do not resend that same report blindly, because a duplicate report can count against the researcher rejection rate. That unknown status blocks resending the same finding, not submitting distinct verified findings the authorization covers, and holding those siblings only gives the private duplicate clock more time.

- When a later resend is necessary, say in the report that an earlier attempt ended without confirmation.

- Report an unknown outcome to the user plainly, with what was clicked, how long the form hung, and what check will settle it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [HackenProof](https://hackenproof.com/) for program pages with gates, fees and payout terms. Carry the program name into `browser.browse` and verify the gate, fee and payout currency live there.

- [Immunefi](https://immunefi.com/) for program pages with submission fees and payout terms. Carry the program name into `browser.browse` and verify the fee, refund rule and payout currency live there.

## Alternatives for better results

- When a program is gated by reputation, prefer an ungated program with a live payout in stablecoin to build reputation while the finding stays banked.

- When no free only constraint applies and a fee is high relative to the likely severity, ask the user whether to hunt a lower fee program instead.

## Detail files

- `references/lessons.md` holds the dated Dec 2026 failures behind these rules. Open it with `muse.read` when a rule needs its reason or when judging whether a new case matches an old failure.
