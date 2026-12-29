# Mobile Viewport Check

Check a web app at phone width in a real browser before Yukka tests it on her phone. Use this skill for any mobile layout check, screenshot run, or responsive bug hunt.

## Know the limits first

- The cloud browser cannot be resized to about 390 pixels. A cloud browser check is not a mobile check.
- The local browser harness can emulate a phone viewport through CDP. That is the working path for mobile checks on this machine.
- Playwright is not installed. Do not install it for this. The harness CDP route is the working path.
- A generic subagent cannot operate a live browser. Write the plan and the commands here, and let an agent with browser access run them.

## Start the local harness

- Start Chrome and the egress forwarder with `bash ~/workspace/custom-skills/browser-harness/scripts/start-chrome.sh`.
- The dedicated Chrome runs headless on CDP at `http://127.0.0.1:9333` with a separate automation profile.
- Never use the main personal profile for autonomous tasks. The dedicated profile holds no logins.
- Restart both processes with the same start script after a VM reboot.
- Run the harness with `BH_HOME` set to the skill `.bh-home` directory, `BH_RECORD=0`, `BU_CDP_URL=http://127.0.0.1:9333`, and `BH_TAB_MARKER=0`, using `.venv/bin/browser-harness` under `~/workspace/custom-skills/browser-harness/`.
- Read `~/workspace/research/browser-harness/interaction-skills/viewport.md` and `~/workspace/research/browser-harness/interaction-skills/screenshots.md` before the first run of each kind.

## Emulate the phone viewport

- Set the device metrics to 390 by 844 with a device scale factor of 2 through CDP `Emulation.setDeviceMetricsOverride`.
- Enable mobile touch emulation when the check needs tap behaviour.
- Open the page in a fresh tab with `new_tab(url)` and keep one working tab per task.
- Read the page state back after every consequential action before reporting success.

## Run the CheckFirst mobile checklist

- Confirm all four tabs render and the sticky tab bar stays opaque while scrolling.
- Confirm the score dial fits the width with no horizontal overflow.
- Confirm the wallet half is reachable from the token tab and the Learn tab lessons read cleanly.
- Confirm every Check-first link opens the right tab and half.
- Confirm tap targets are reachable and text never clips at 390 pixels.
- Capture each screen with the harness screenshot helper into the project screenshots folder, and read every shot back before calling it good.

## Rules that never bend

- Never call a build final before Yukka tests it herself on her phone. A local emulation is a pre-check, not her verdict.
- Keep recordings off. Run `browser-harness recordings disable` when the state shows anything else.
- Never run the harness unattended on the main profile, and stop at any login, payment, confirmation, or consent dialog.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [CheckFirst demo](https://dadapy04.github.io/cekdulu/) for the live app at phone width. Carry the checklist above into the harness run and verify each item there.
