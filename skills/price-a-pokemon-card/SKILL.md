---
name: price-a-pokemon-card
description: Look up what a Pokémon card is worth with Carded. Use when someone asks for the price or value of a Pokémon card, raw or graded, or which printings of a card exist.
---

# Price a Pokémon card

1. Call `search_cards` with the card's name and anything else the person gave: set, card number, printing. If they named a condition or a grade, pass it as `condition`.
2. One result: that is the card, and the result already has its price. Don't search again or call `get_card_price` for the same condition.
3. Several results: list the printings with their prices and ask which one they have. Don't pick one for them.
4. For another condition or grade of the same card, call `get_card_price` with its `card_id`.

When you answer:

- Say the price in words, with the printing, the condition and the date it's as of. For example: "A Near Mint Umbreon VMAX 215/203 from Evolving Skies is $1,896 as of December 26." The card on screen shows the same number.
- Prices are in US dollars. Each one is an estimate from sales, not an appraisal or an offer.
- If Carded has no price for that condition, say so. Don't fill in another condition's price or a guess.
- Carded only covers Pokémon cards. It doesn't read photos or price a whole list at once.
