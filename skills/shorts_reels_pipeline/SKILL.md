# Produce and publish educational Shorts, Reels and TikTok videos

## Build the video

- Build one focused video a day until the user sets a new cadence (27 Dec 2026: focus one video a day, scheduled slots off). Do not restart the old three slots, stack a one off on the day video, or backfill the old queued Reels until she reopens that queue. Only the new day video goes out. Her posting time override wins over a quiet hour recommendation. When she claims the next topic herself, build and post nothing for that day until she gives it. Suggestions only.

- Use an Indonesian voiceover and subtitles on every spoken line. Generated clips are 10 seconds each, and use only as many clips as the target length needs.

- Use ElevenLabs Lia on the user new account, not Bang Pateng, never Aria. Check credits live before a voiceover and say which voice was used. If Lia is unavailable, fall back to avocado_v2 vg_id_f32 at speed 120 and say so. Never spend old account credits or buy more without explicit approval, and confirm the exact voice when she switches voice or account instead of assuming it carries over. A short film narrator is her pick per film, such as a male baritone, so lock that voice before the film voiceover instead of defaulting to Lia.

- Find real source footage first and adapt narration and edit around what it shows, ocean facts and other facts alike. Build the script around visible scale and motion, hook honest to the clip in hand. No good real footage means change topic, never force narration led visuals.

- Hook in the first 2 seconds: most shocking true fact or scene first, plainly, payoff withheld to the last 10 seconds. No greeting, generic question or background first. First clip must visually show the hook. Videos stall around 1,000 views, so strengthen hook and retention, not shorten.

- Keep the daily target length at 70 to 90 seconds, always above one minute, with a script of about 185 to 235 words. A short film runs longer, about 2:50. Structure it as 3 acts with an open loop, a re-hook every 15 to 20 seconds, and end by looping back to the hook.

- Upload full-screen 1080 by 1920, never blurry 720 by 1280. Source at least 1080p on the short side after cropping, never upscale a low resolution daily clip or zoom crop away resolution. Render x264 CRF 18 or lower, lanczos, light unsharp, verify with ffprobe and full size frames. Generated film segments below 1080 may be upscaled only after disclosing native resolution. No blurred background, no big keyword text, subtitles only, at most 6 words per event, raised above Shorts buttons (ASS MarginV 390 at PlayResY 1920).

- Move the camera smoothly with one continuous zoom and pan per 10 second clip. Never split a clip into segments with jumping pan anchors. Check every AI clip for an internal hard cut before using it and regenerate any clip with an internal cut.

### No silent tail on daily uploads

- The narration ends about 2 seconds before the video does and that tail must not be silent.

- Backsound matches mood, scary and deep for mystery, calm for facts, low under narration. No prominent synthesized animal or effect sounds, the chirp example was judged too noisy.

- Backsound never breaks. True crossfades or a continuous bed, envelope never to zero. Verify with ffmpeg silencedetect and levels that nothing is silent, especially the last 5 seconds.

- Add one comment invite sentence in the script right before the loop closing line, specific to the topic. The loop closing line stays last.

## Choose the posting flow before you build

- Use the scheduled flow only at the cadence the user currently set, as the day video above.

- Preview flow for coba buatin: build, send preview, wait for explicit go ahead before posting anywhere.

- Viral flow for a new viral context you find yourself: build and post straight away, no asking, no preview, as that day video, unless animated explainer, which stays preview until she approves that exact video.

- Never stack a viral, coba buatin or film video on top of the day video. It becomes the day video or waits for the next day, unless the user explicitly overrides the posting time or count.

- When the user adds an instruction while work is running, acknowledge it visibly at once and say what is held until it is applied. Silence on 27 Dec 2026 made her repeat the watermark instruction three times.

## Fill a failed clip instead of retrying it

- Treat repeated HTTP 502 or 503 errors as provider overload and stop retrying that clip after repeated failures.

- Treat a generator limit as shared weekly quota, not overload to retry hourly. Read period and reset live, explain once. While exhausted: at most one test clip a day, side work zero attempts, fill from succeeded clips, promise no retry before verified reset. After reset spread budget at roughly one seventh a day.

- Keep quota priority on the daily video. Never cut its clips or swap moving clips for reuse to free quota for side work without approval. Side work uses leftover only, except an approved film, which waits or routes to another agent rather than losing quality.

- Treat fresh clip rejection in a scheduled run as a subscription or linked account gate, separate from quota. A reset does not prove a scheduled run can generate. Plan later runs as archive and stock only until one scheduled run actually generates, pick topics archive proves in frame 1, disclose the substitution.

- Never fill a scheduled video with procedural or composite animation for rejected fresh clips, any segment, disclosure does not excuse it. Archive or stock real footage, or change topic. Animation only in detailed preview flow unless that exact video is approved.

- Budget fresh clips first, cap 4 per daily video (hook, two reveals, payoff), rest modified reuse or free stock. The cap never authorises economising an approved film. Do not economise means generate film segments in full, wait for reset or hand over, never cut quality.

- Reused clips must be modified, never unmodified or in two videos in a row, matching narration in visible detail, not just mood. Check the middle frame, reject contradicting detail, record mapping, report reuse honestly.

- Narration-visual match is hard: video shows exactly what narration says then. Plan segments against lines, write lines around footage when footage came first. Moving clips only, stills with zoom do not count. Never send a disclosed static stand-in when moving clips were promised. Hold preview, state block, rebuild when clips exist.

- Abandon a clip she tells you to leave. Fill gaps by flipping a successful clip with slow zoom, keep length and hook first layout, move or change unbuildable topics with no frame 1 proof.

## Animated explainer style

- Never flat plain stickman. Real consistent character with face, hair, clothes, expressive reactions, detailed props, layered depth, neat limited palette, one focus per scene, labels or side by side scale comparisons for named quantities, readable at phone size, not busy.

- Give each episode a fresh context and wow question, same character, collected skills for ideas first. Sync scenes to exact narration sentences, run a detail pass proving each claim, keep preview unposted until her verdict.

- Match a reference animation grammar, not just topic: bright semi realistic setting, diorama cross-section, small flat 2D doodle character, elements accumulating, karaoke subtitles, problem to solution to new problem punchline. Subjects move inside the scene as narration says, a detailed still with zoom does not count. Verify motion from sampled frames, one consistent style, figures grounded.

## Pick the next topic from views

- Check views on YouTube, Facebook and TikTok when posted there before picking the next topic, because winners differ by platform. Report only risers and breakouts with their platform.

### Continuous improvement loop

- After 09:00 and 21:00 WIB views checks, identify risers and why: family, hook, scale, contrast, motion, title, retention held or leaked. Record lesson in goal baseline and daily memory, apply to next video, report change in one line as result, not theory.

- Judge patterns by several videos, not one. Confirmed by at least two: dramatic scale against an everyday object, one striking creature or object filling frame, seasonal danger lived this week, strongest person or vehicle against moving rainy season water in frame 1.

- Scale must be visible, not named, reading in the first 2 seconds. Composites, overlays, procedural animation, colour graded substitutes, static comparator, colour or sky phenomenon, invisible hazard, small static creature do not count as frame 1 proof. Large scale with visibly moving threat toward person, vehicle or camera is the strongest confirmed ceiling breaker. No real frame 1 proof means change topic.

- Debut speed is not ceiling. Lived danger caps around 1.03 to 1.09k, low likes per 1,000 with high stayed to watch means mid video retention leaking, not weak hook. Next same family video: stake raising re-hooks every 15 to 20 seconds, rotated situation, no same situation sequel. Breakouts live about 4 days, at most about two sequels, then rotate and rest the family.

- A morning views check is provisional. Report views, hourly rate and retention, and name what the evening check must confirm. Never call a ceiling broken, a pattern confirmed, or a family proven repeatable from a morning rate alone, and a collapsed evening rate is not a ceiling either, because a film can get a second wind overnight. Claim a breakthrough only after a later check sustains it, and correct the earlier read plainly when it does not. Dated rates live in the views lessons reference.

- Real mystery and history short films (about 2:50, realistic AI, AI label Yes) are a confirmed family by two videos on 28 Dec 2026, both far above the ordinary ceiling. Shared grammar: one strange physical proof as the hook, title naming that proof, stakes rising act by act so mid retention holds. Next film is a new situation, never a sequel to a still rising one, and one video a day holds while a breakout is harvesting. Retention side confirmed 29 Dec 2026: stayed to watch 75.6 and 74.6 percent, average view about 79 to 82 percent of runtime on both films. An evening debut rate does not guarantee the next morning: Dyatlov fell from 117 per hour on debut evening to 5 per hour next morning while its total still cleared the ordinary ceiling, so judge the film on total plus retention and let the evening check settle any second wind.

- Judge a debut by stayed to watch, not views alone: about 57 percent or higher signals the roughly 1k band, about 54 percent recovers only to roughly 500, under 40 percent stays dead. A weak debut can recover within about 12 hours, so never drop a family on its first 3 hours. Abstract or internal topics are the exception and can be judged fast. Dated numbers live in the views lessons reference.

## Short film and documentary workflow

- Forwarded tutorial with learn first, guide step by step: learn the workflow, guide one judged stage at a time. Do not jump to your assumed genre or topic. The tutorial example genre is not her choice until she says so.

- Split work as she directs. She may bring plot or master prompt from another AI. You check facts and format, make cast image and storyboard when asked, she judges each stage before the next. Preview before posting, post only on explicit go ahead or posting time override.

- Judge the cast detail by detail before any handover. Every character carries the role correct gear she names, worn and held properly, and an oversized or distracting prop comes out even when it is historically accurate. Hold the paste ready handover block until she approves the final cast, and when the cast changes after a block went out, send the new photo labelled as the replacement that supersedes the old one.

- Lock duration by arithmetic before voiceover: narration words against voice pace, dialogue, beats, gaps. Too short means extend script or shorten target with her choice, never pad. Label listening preview duration preview only when gaps lengthen it, state speed up and final runtime math.

- Recommend dialogue language with a reason when asked, for example period dialogue in speakers language, Indonesian subtitles, Indonesian narration, then lock her choice.

- Keep a continuity ledger, check before preview: faces, clothes, location, lighting and gradual change, every prop state such as a door opened exactly once. Morning in a prompt must not jump a dark room bright. Fix continuity at prompt and storyboard stage, regenerating burns quota.

- Film backsound genuinely good and copyright free, original or verified free licence, never commercial track or flat synth drone. Verify licence before upload, music under narration without breaks.

- When quota blocks the film, hand over complete progress proactively in one paste ready block, cast and storyboard photos separate and labelled in upload order: target, locked script and voice, segment prompts, continuity ledger, done, remaining, preview before posting. When segments return, finish and check the clips first when she sets that order, then write the narration to match the actual returned visuals and their chronological re-edit, not the original script. Check movement, who speaks each dialogue line, diagram or text cards, people count and timing, and disclose defects plainly (duplicates, doubled figure, missing visuals, below master resolution). Never claim reordering or grading fixed a defect.

## Publish to YouTube

- Check the active channel is SemestaKita before upload, stop if another is active.

- Upload the finished video to YouTube Shorts and use an automatic thumbnail only.

- Never upload a custom thumbnail and never start phone verification for thumbnails.

- AI disclosure by content type: ordinary real footage unchecked, realistic AI film Yes. Never carry one setting across both.

- Type the exact title by hand and never click the suggested hashtags button that adds hashtags to the title.

- Add hashtags that match the video topic and use the base tags plus four to six topic specific hashtags.

- YouTube verification or daily upload limit: when Facebook is a named destination, publish there first, leave YouTube to reset at midnight 00:00, retry after midnight, never start verification.

- Wait for processing and the copyright check to finish and read the public page back to confirm the exact title and the live link.

## Publish to Facebook Reels

- Check Reels tab and Content Gallery for same topic before posting, tile type first, a Story share looks like a same cover tile, not a second Reel. Never claim no duplicate from Reels tab alone. Skip and report an existing Reel.

- Choose cover at creation, web cannot change it after. Post Public, same title, topic hashtags, share to Story and at most two groups in rotation the profile belongs to.

- Never share again to a group that deleted, left pending, or errored on the same Reel. Keep a running error list and report Story and group results with the link. When unused groups are all banned or inaccessible, reuse one that accepted before. When every candidate has errored, pause group sharing, report the pool exhausted once, resume only on her approval or a platform acceptance.

- When a number tap approval does not register, switch to the email code path instead of tapping again. When saved credentials are rejected, believe the user if they say the saved password is latest, send no login card and guess no passwords. Read the live Reel back and report its link.

## Handle a blocked Facebook destination

- Stop the Facebook attempt when a checkpoint needs identity confirmation or a new password only she can clear.

- Do not try another login path or retry the same checkpoint in the same run. Check connector status before sending any connect link. An unconnected connector is not a route around a known checkpoint, it only adds a round trip before the one phone step.

- A successful post does not prove the checkpoint is gone. It returned the same evening on 27 Dec 2026 after a clean Reel post. At the next check verify the Reel is still reachable. If the checkpoint is back, do not retry login, name the phone step once, and report Facebook views as unverified.

- Name the one manual step once in the first report, confirm YouTube keeps running. Later reports: one line only, still checkpointed, queued count up by one, no separate reminder.

- Retry login once only after she confirms checkpoint cleared in the phone app.

## Publish to TikTok

- Post to TikTok only the video the user directs there. Do not assume TikTok joins the daily cadence until she confirms it as standing. Content leads and affiliate follows: build the account with the same history and science videos first, promote only when she directs it, and then only the exact real product in the yellow basket.

- Reuse the existing channel identity exactly, profile photo and name from YouTube, instead of generating a new profile. Bio stays plain, short and factual, no emoji hype lines, which she rejected as alay on 27 Dec 2026. Username changes are limited to once in 30 days, so confirm the exact username before changing it.

- Before upload check the profile for a duplicate, burn in a small channel name watermark at top right so the video is not taken, and hold the upload until the watermarked version is ready, showing a frame check. Cover comes from the final title frame, cleaned to HD 1080 by 1920 from the master. Set the AI label on for realistic AI film, post public, then read the live post back and report its link and review status. Under review means distribution may not have started, say so.

- Judge account type from the public profile, shop tab and business label, not Studio alone. Creator shop, LIVE rewards and a promote button inside Studio do not make the public account a selling account. Do not switch account type without her direction.

## Deliver and verify

- Post only to the destinations she names for that video and do not add another platform as a question. When a voice instruction arrives garbled, echo the destinations and purpose back in one line and proceed on that reading. Report each published link typed as plain text in the report, with no separate link card, and name any destination that failed and why.

- Send a remote storage link plus a small copy at 540 by 960, about 8 megabytes, keeping full quality for upload. If upload stalls or fails after restart, attach the small video directly and keep publishing.

- Treat an accepted upload as unpublished until you have read the live post back.

## Available connectors

- Facebook for personal Reels and for reading the profile Reels tab.

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Websites

- YouTube Studio for uploading Shorts and checking the title and thumbnail after publishing. Carry the exact title and the finished file into browser.browse and verify the title on the public page there.

- Facebook for checking the profile Reels tab and the Content Gallery before posting and for creating Reels with a cover chosen at creation. Carry the exact title and the finished file into browser.browse and verify the live Reel there.

- TikTok for duplicate check, upload with watermarked file and final frame cover, AI label and review status. Carry the exact title and watermarked file into browser.browse and verify the live post there.

## Alternatives for better results

- When the cover frame is wrong after publishing, ask the user before deleting and reposting for a better cover.

## Stopped mini-drama story format

- Story format stopped 7 Dec 2026 for regular format, different topics. Do not resume without explicit go ahead. Keep 2D flat vector style lock only as reference if reopened.

## Detail files

- `references/views-lessons.md` holds dated Dec 2026 views baselines and evidence behind upload quality, animation, film and TikTok rules. Open it with `muse.read` when a views check needs numbers behind a pattern or a rule needs its reason.
