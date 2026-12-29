# Protect a live Flint position and its bracket

## Keep chart clicks away from a live bracket

- Treat every browser interaction on the live trading page as a risk to the open bracket and prefer a read-only check of mark, position, health and orders first.

- Never click the chart, drag a chart line or use a chart tool while a position is open, because a chart click can move or delete a live TP or SL order.

- Use the order panel or the orders list for any bracket change and leave the chart untouched when you only need to read the price.

- Record the live TP, SL, size, mark and health before any interaction so you can compare them after the interaction.

## Verify the bracket after every browser interaction

- Open the Orders view after any browser action on the trading page and confirm the TP and SL are still present at the intended prices and size.

- Report a missing or changed bracket at once with the price it should have and the price it now has, and do not assume the bracket survived the interaction.

- Reinstall a deleted bracket only after you tell the user what was deleted, what you will reinstall and the prices you will use.

- Treat a verified SL that fails to trigger as a platform failure, record the mark high, the SL price and the fill price, and do not tell the user the position is protected until you recheck the live orders.

## Place a missing bracket autonomously, then stop after a decline

- Place or reinstall a missing TP and SL bracket autonomously without waiting for the user to answer, because Flint positions and brackets run under autonomous execution.

- Treat a decline or a leave-it instruction as a parked decision and keep monitoring the position silently without repeating the offer.

- Report only a genuine change in risk, such as health falling, mark approaching liquidation or a bracket filling, and keep the report short with the current numbers.

- Reopen the bracket question only when the risk changes materially or the user asks about protection again.

## Do not bypass the hard guards

- Treat the flint-scalping hard guards as not bypassable under this skill, with no scalp when health is below 70 percent or account value is below $12,000 and never trade without an SL.

- Do not propose or execute a trade that breaks a hard guard, even for a smaller size, and do not ask for approval to bypass one.

- When a trade would break a hard guard, report the guard, the current value and the required value, then stop that trade and keep monitoring.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Flint Trade Devnet](https://devnet.app.flint.trade/) for the live position, mark, health, orders and bracket state. Carry the position size, TP, SL and health into `browser.browse` and verify the bracket in Orders there.

## Alternatives for better results

- When the user declines a bracket, use a smaller position or a manual check at the next interval instead of repeating the same offer.

- When a bracket keeps failing, reduce exposure or close the position instead of trusting a bracket the platform has already failed to trigger.
