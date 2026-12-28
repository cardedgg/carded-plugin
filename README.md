# Carded for Grok Bot

Ask what a Pokémon card is worth and get the price for the exact printing and condition, raw or graded.

Free and read only. There's no account and nothing to sign in to or set up.

## Try it

- "What's a Near Mint Umbreon VMAX 215/203 from Evolving Skies worth?"
- "How much is a Shadowless Base Set Blastoise in LP?"
- "Which Charizard ex printings are in Obsidian Flames?"

## What's in here

| File | What it is |
|---|---|
| `.cursor-plugin/plugin.json` | The listing details |
| `mcp.json` | The address of Carded's server, `https://mcp.carded.gg/grok/mcp` |
| `skills/price-a-pokemon-card/SKILL.md` | How to look a card up and say its price |
| `assets/icon.png` | The Carded icon |

## The two tools

Both only read. Neither can change anything.

- `search_cards` finds printings by name, set, card number or the words collectors use, with each one's price.
- `get_card_price` gives the price of one printing in one condition or grade, with the date it's as of.

Prices are in US dollars. They draw on in-store sales from card shops, recent eBay sales and TCGplayer market prices. When there isn't enough data, Carded says so.

## Privacy, terms and help

- [Privacy](https://carded.gg/privacy#connector)
- [Terms](https://carded.gg/terms#connector)
- [Support](https://carded.gg/support), or hello@carded.gg

## License

The files in this repository are under the MIT License. The Carded name and icon belong to Carded LLC. Prices and the service behind the server address are covered by the terms above.

Carded is an independent app, not affiliated with, endorsed by, or sponsored by Nintendo, The Pokémon Company, Creatures Inc., or Game Freak.
