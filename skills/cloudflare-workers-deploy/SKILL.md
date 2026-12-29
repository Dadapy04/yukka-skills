# Cloudflare Workers Deploy

Deploy and verify the Cloudflare Workers that CheckFirst and RugRadar depend on. Use this skill whenever a Worker file changes or a Worker stops answering.

## Know the account and the Workers

- The account is `rizkaaulia2920@gmail.com` with ID `2d681fb3371d00e78e36fa288024a288` and subdomain `dadapy04.workers.dev`.
- `rugradar-proxy` is the RPC allowlist proxy. CheckFirst uses it for wallet RPC calls and RugRadar uses it for token data.
- `cekdulu-ai` is the AI and live link fetch Worker behind CheckFirst.
- The Cloudflare dashboard blocks the cloud browser with a Turnstile challenge. Use the API only, never the dashboard.

## Deploy the proxy with cf.py

- Deploy with `python3 ~/workspace/custom-connectors/custom.cloudflare/bin/cf.py deploy 2d681fb3371d00e78e36fa288024a288`.
- The script deploys `SCRIPT_NAME` rugradar-proxy from `~/workspace/dev3pack-token-scanner/worker/rugradar-proxy.js`.
- Back up the Worker source before editing it, with a name like `rugradar-proxy.js.bak-YYYYMMDD`.
- Verify the token with `cf.py verify` and list accounts with `cf.py accounts` when a deploy fails at auth.
- Read the script back with `cf.py get-script <account_id>`.

## Deploy cekdulu-ai with its own script

- Copy the current Worker file from the repo clone into `~/workspace/slayhacks-cekdulu/worker/cekdulu-ai.js` first when the repo copy is newer.
- Deploy with `python3 ~/workspace/slayhacks-cekdulu/worker/deploy-cekdulu-ai.py deploy 2d681fb3371d00e78e36fa288024a288`.
- Confirm the bytes with `python3 ~/workspace/slayhacks-cekdulu/worker/deploy-cekdulu-ai.py get-script 2d681fb3371d00e78e36fa288024a288`.

## Fix error 1042

- Error 1042 means the workers.dev route is disabled for that script.
- Enable it with a POST to `/accounts/{account_id}/workers/scripts/{name}/subdomain` with the body `{"enabled": true}`.
- Retry the deploy after the route is enabled.

## Read the get-script result correctly

- A `get-script` answer of match false is a false alarm. The Cloudflare GET returns the multipart upload envelope, which adds 184 bytes around the script.
- Diff the inner script content against the local file instead of trusting the match flag.
- Confirm the deploy by calling the Worker live. A matching live answer beats any metadata flag.

## Secrets

- The Helius API key lives only as the `rugradar-proxy` Worker secret. Its value is never recorded anywhere.
- Set it with `cf.py set-secret <account_id>`. The script reads the key from the local dist bundle and never prints it.
- Never write a token or a key to a file, to the repo, or into chat. The token comes from the custom Cloudflare connector at runtime.

## Verify live after every deploy

- Call the Worker endpoints directly and confirm real data comes back.
- For `cekdulu-ai`, confirm the AI answers and the live link fetch work in the app with the `checkfirst-build-verify` skill.
- For `rugradar-proxy`, confirm the wallet check still finds all token accounts and the token scan still scores.

## Available connectors

- [Cloudflare](~/workspace/custom-connectors/custom.cloudflare/CONNECTOR.md) for the API token and the cf.py helper this skill uses.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
