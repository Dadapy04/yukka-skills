# CheckFirst Submission

Finish the SLAY HACKS submission for CheckFirst with screenshots, an English demo video, and the Devpost form. Use this skill when the code is done and the submission pack in `docs/SUBMISSION.md` is the work left.

## Deadline and order

- The deadline is Monday 8 Dec 2026 at 05:00 WIB.
- Work in this order: deploy the Worker when it changed, run the smoke test, capture the screenshots, record the demo video, fill the Devpost form.
- A submission missing only the video still scores, so finish the first three steps before the video.

## Smoke test the live site first

- Open the live demo on a phone-width window and confirm each item below.
- BONK reads 79 to 81 with the explanation badge saying AI.
- PYUSD reads 0 High Risk.
- Check Link with the fake airdrop try reads High Risk and shows a Live fetch row with the final destination.
- Watch this token on the BONK result shows the Watched chip.
- Compare with the PYUSD mint shows two dials side by side.
- Download share image saves a 1080 by 1080 PNG.
- Make Content with Create Script from Check Result shows the badge in range 80 to 95.
- Fix anything that fails in code. Never work around a failure inside the demo.

## Capture the screenshots

- Capture the 15 shots listed in `docs/SUBMISSION.md` section 3 and `docs/DEVPOST.md`.
- The shots cover the PYUSD 0 result, the BONK breakdown with the holder bar, the fake airdrop link, the Shorts script, the How the score works panel, the price chart, a Watched row with a dropped badge, BONK versus PYUSD, the downloaded share card, the sell test, the holder groups, the creator panel, the liquidity lock, the wallet check, and an explanation with its figures.
- Capture at phone width. The local browser harness can screenshot at 390 pixels with the `mobile-viewport-check` skill, and a phone capture is the fallback and the final gate.
- Name each file by its shot number and subject, and keep them under the submission folder for the project.

## Record the demo video

- Record 2 to 4 minutes. The shot list with the words for each second is the table in `docs/DEVPOST.md`, which runs 2 minutes 20 seconds.
- Narrate in English with voice `avocado_v2:MAI_01` at speed 115. Never use the Shorts voice for this video.
- Record the phone screen with the phone recorder at phone width.
- Show the live fetch row and the score dropped badge on screen. They are the two things a screenshot cannot prove.
- The v1 video at `~/workspace/slayhacks-cekdulu/demo-video/cekdulu-demo-video.mp4` is stale because it is in Indonesian. Do not submit it. Re-record after the product freeze.

## Fill the Devpost form

- Devpost registration and the form submit are Yukka's manual steps. Prepare every field and never submit the form for her.
- Title is CheckFirst, check a token or a link before you trust it.
- Tagline is Check first, trust later.
- Demo link is `https://dadapy04.github.io/cekdulu/` and code link is `https://github.com/Dadapy04/cekdulu`.
- Video link is the recording from the step above.
- Built with is TypeScript, React, Vite, Solana, Cloudflare Workers, Workers AI, Helius, DexScreener, RugCheck, Jupiter, GitHub Actions, GitHub Pages.
- Paste What it does, How we built it, Challenges, What we learned, and What is next from the matching sections of `docs/DEVPOST.md`.
- Set the repo description to CheckFirst, check a Solana token, check a suspicious link, then turn the result into a Shorts script. Check first, trust later.
- Add the repo topics `solana`, `hackathon`, `cloudflare-workers`, `react`, `vite`, `security`, and `phishing`.

## Eligibility is resolved

- The Devpost page short list says Students only, but the body copy welcomes developers and independent builders.
- The organizer confirmed by email on 30 Nov 2026 that graduates and non-students are welcome and prize-eligible. Submit to this event.
- The fallback event is Pi Next with a 6 Jan 2027 deadline and a free theme. Nothing in the app ties it to this hackathon beyond the words SLAY HACKS 2026 in the header and footer.

## Prizes and dates

- Cash prizes total 4,500 dollars, with Grand 2,000, Runner-up 1,200, 3rd 800, and Best Beginner 500, plus certificates.
- Judging runs 8 to 14 Dec 2026 and winners are announced 16 Dec 2026.
- Judging weights are Innovation 25 percent, Technical 25 percent, Impact 20 percent, AI 15 percent, and UX and Presentation 15 percent.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for the repo description and topics. The demo video is uploaded to YouTube through the browser, because no YouTube connector is installed.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Devpost SLAY HACKS](https://slayy-hacks.devpost.com) for the submission form and the rules. Carry the prepared field values above into the form and verify each pasted section matches `docs/DEVPOST.md`.
