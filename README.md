# The Sauna Atlas (Canada) MCP server

Remote MCP server for **[The Sauna Atlas](https://thesaunaatlas.com/)**, a guide to every sauna, bathhouse and Nordic spa in Ontario and Quebec, with prices, rules and booking links checked against each venue's own website.

- **Endpoint:** `https://thesaunaatlas.com/mcp` (streamable HTTP, no auth)
- **Site search for agents:** `https://thesaunaatlas.com/.well-known/search?q={query}` (GET or HTTP QUERY, returns Markdown)
- **Open data:** [places.json](https://thesaunaatlas.com/data/places.json) · [places.csv](https://thesaunaatlas.com/data/places.csv)

## Tools

| Tool | What it does |
|---|---|
| `search_places` | Find saunas and Nordic spas by place, price, age rules and type |
| `get_place` | Full checked facts for one venue: weekday and weekend price, what's included, minimum age, attire, booking rules, hours, source links and check dates |
| `get_booking_links` | The venue's own booking page for a date and party size |
| `get_live_slots` | Live availability where the venue's booking system exposes it |
| `get_gift_cards` | Gift card links and current offers |

## Guides on the site

- [Nordic spa and sauna prices in Ontario and Quebec](https://thesaunaatlas.com/prices/)
- [Spa and sauna gift cards](https://thesaunaatlas.com/gift-cards/)
- [Best Nordic spas in Ontario](https://thesaunaatlas.com/best/nordic-spas-ontario/)
- [Cheapest Nordic spas in Ontario](https://thesaunaatlas.com/best/cheapest-nordic-spas-ontario/)
- [Nordic spas near Toronto](https://thesaunaatlas.com/best/nordic-spas-near-toronto/)
- [Saunas in Toronto](https://thesaunaatlas.com/best/saunas-toronto/)
- [Saunas in Ottawa](https://thesaunaatlas.com/best/saunas-ottawa/)
- [Family-friendly saunas in Ontario](https://thesaunaatlas.com/best/family-friendly-saunas-ontario/)
- [Wood-fired saunas in Ontario](https://thesaunaatlas.com/best/wood-fired-saunas-ontario/)
- [Nordic spas in Quebec](https://thesaunaatlas.com/best/nordic-spas-quebec/)
- [Nordic spas near Montreal](https://thesaunaatlas.com/best/nordic-spas-near-montreal/)
- Regions: [Toronto](https://thesaunaatlas.com/region/toronto/) · [Greater Toronto Area](https://thesaunaatlas.com/region/greater-toronto-area/) · [Ottawa](https://thesaunaatlas.com/region/ottawa/) · [Hamilton and Niagara](https://thesaunaatlas.com/region/hamilton-and-niagara/) · [Muskoka and Haliburton](https://thesaunaatlas.com/region/muskoka-and-haliburton/) · [Southwestern Ontario](https://thesaunaatlas.com/region/southwestern-ontario/) · [Laurentians](https://thesaunaatlas.com/region/laurentians/)

## Connect

```json
{ "mcpServers": { "sauna-atlas": { "type": "http", "url": "https://thesaunaatlas.com/mcp" } } }
```

Prices are before tax unless a venue says otherwise. Nobody pays for placement.
