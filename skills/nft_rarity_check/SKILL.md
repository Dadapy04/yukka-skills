# NFT Rarity Check

## Identify the token first

- Ask the user for the collection contract address and the token ID when either is missing.

- Accept a marketplace link as a starting point and read the contract address and token ID from it before checking rarity.

- Do not start from a wallet balance command because wallet commands do not return NFT traits or rarity ranks.

## Get traits from on-chain metadata

- Prefer the token metadata record over the marketplace display page for traits.

- Read the token URI from the collection contract and fetch the metadata file it points to.

- Treat the artwork image as an image only and never turn colours or shapes seen in it into traits.

- Verify that an artwork file belongs to the token by checking that its file reference matches the token ID before confirming the image.

## Work around blocked sources

- Try a second public gateway when the first metadata gateway fails and try again later when every gateway fails.

- Try the marketplace data panel again after a backend error instead of treating one failed load as proof that traits do not exist.

- Send a short progress update while a browser check runs long so the user knows the check is still moving.

- State which source failed and which route you tried next instead of only saying the check is slow.

## Present rarity honestly

- Report the trait list only when you read it from metadata or from a source that publishes traits.

- Say plainly that no official rank exists when the marketplace shows no traits and no rarity source lists the collection.

- Compute a trait frequency estimate only when trait data for the full collection is available and label the result as an estimate with its basis.

- Answer a challenge to an image by rechecking the source file for that token ID and reporting what the recheck showed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer to retry the metadata fetch later when a gateway or marketplace backend is down instead of closing the question with an invented rank.

- Offer to check a different rarity source when one source lists the collection and another does not.
