---
name: on-chain-price-accuracy
description: Accuracy rules for ALL NFT listings, price binding, smart contract interactions, and marketplace transactions. Verify chain, payment token, and decimals on-chain; use BigInt arithmetic; simulate and decode back before signing; exact price match or STOP.
---

# ON-CHAIN PRICE ACCURACY

For ALL NFT listings, price binding, smart contract interactions, and marketplace transactions:

1. ALWAYS identify the blockchain, payment token contract, token decimals, and marketplace ABI before setting a price.
2. NEVER assume decimals. Native BNB uses 18 decimals, but tokens such as USDT must be verified directly from their contract using `decimals()`.
3. Convert human-readable prices into base units using precision-safe BigInt arithmetic. Never use floating-point calculations for on-chain amounts.
4. Encode the value into HEX/ABI using the exact format expected by the marketplace.
5. BEFORE signing or broadcasting, simulate the transaction and decode the encoded price back into human-readable units.
6. Verify that the decoded listing price EXACTLY matches the user's requested price and currency.
7. If anything is uncertain or mismatched, STOP. Never guess, silently round, or execute an unverified price.

**ABSOLUTE RULE: USER PRICE = MARKETPLACE LISTING PRICE. ZERO TOLERANCE FOR DECIMAL, HEX, OR PRICE-BINDING ERRORS.**
