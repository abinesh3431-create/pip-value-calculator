# Pip Value Calculator

A simple forex position size calculator built with HTML, CSS, and JavaScript in one file (`index.html`). No libraries are used.

## How to use

1. Open `index.html` in a browser.
2. Enter your account balance, the risk percentage, and your stop loss in pips.
3. Click **Calculate** to see the money you are risking and the suggested lot size.

## Formula

```text
Risk amount = Account balance x (Risk % / 100)
Lot size = Risk amount / (Stop loss pips x Pip value per lot)
```

This example uses a pip value of $10 per standard lot, which is common for many USD-quoted pairs. Always check the pip value for your pair and broker before trading.

## Example

Balance $1,000, risk 1%, stop loss 20 pips:

```text
Risk amount = 1000 x 0.01 = $10
Lot size = 10 / (20 x 10) = 0.05 lots
```
