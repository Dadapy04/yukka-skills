# Send a voice note in the saved voice

This amendment to Spoken Audio applies when the user asks to hear Muse speak, asks for a voice note in Muse's own voice, or corrects how a voice note sounded. The base skill still supplies synthesis, language and delivery.

## Check the saved preference before the first render

- Search memory with `muse.memory_search` for the saved voice preference before the first render, not after a correction. Apply every saved trait together, such as age register, softness, pace, language style and any named reference voice.

- Treat a named reference voice as a trait target when that exact voice is not in the speech catalog. Approximate its age, warmth and pace, and say plainly that it is an approximation instead of claiming it is the same voice.

- Write the script as casual speech in the user's language and register. Use short sentences and everyday words, and keep announcer, advertisement and presentation phrasing out of a chat voice note.

- Keep softness and age as separate traits. Softer means lower energy and a calmer pace at an adult pitch, never a higher, younger or childlike voice unless the user asked for that.

## Adjust one dimension at a time

- Send one short sample first and ask whether it lands before rendering anything longer in a voice the user has not approved.

- Change one dimension per retry, such as pace or energy or voice choice, and name the one change you made. Changing several at once overshoots, for example from too artificial to advertisement-like to childlike in consecutive samples.

- Check the voice the synthesis actually returned before delivering. A substituted default voice is not the voice the user asked for, so say which voice was used when a substitution happened.

- Save a voice correction to memory before saying it is fixed, and do not call it fixed until the user approves a sample without correcting its sound.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer two short samples that differ in one trait when the user cannot describe the target sound, and let the pick set the saved preference.

- Keep the approved sample script short and reusable as a reference for pace and register on later voice notes.
