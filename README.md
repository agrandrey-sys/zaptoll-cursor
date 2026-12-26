# ZapToll for Cursor

Connects your agent to [ZapToll](https://zaptoll.com), which has 300+ live data tools behind one key: web search, page and PDF reading, stock and crypto prices, SEC filings, US property, flood and hazard data, and more.

The plugin is free. ZapToll itself is paid per run from your own prepaid credits. There is no subscription.

## Install

1. Get a key: open [zaptoll.com](https://zaptoll.com) and choose **Get key**. No account or card is needed, and new keys come with free credit.
2. In Cursor, open **Settings > Plugins**, search for **ZapToll** and choose **Install**. Or type `/add-plugin zaptoll` in chat.
3. Open the plugin's **Configure** screen in the Cursor dashboard and paste the key into **ZapToll API key**.

Then ask, for example:

- "What are NVDA and AAPL trading at?"
- "Check the flood zone for 350 5th Ave, New York, NY 10118."
- "Find Apple's latest 10-K and summarize the risks."

## What the agent gets

Nine tools, so the list stays short. `catalog` finds the right data tool, and the others run it.

| Tool | What it does | Cost |
| --- | --- | --- |
| `catalog` | Searches the tools and shows each one's input and price | Free |
| `property_data` | US property lookup, neighborhood data, hazard screening | Per run |
| `market_data` | Stocks, company filings, crypto, currency | Per run |
| `web_and_data` | Web search, page extraction, public data | Per run |
| `document_data` | PDFs, images, receipts, screenshots | Per run |
| `business_data` | Business listings, company research, synthetic customer panels | Per run |
| `shopping_data` | Shopping, product listings, price tracking | Per run |
| `social_data` | Public social profiles, posts and video details | Per run |
| `watch` | Repeats a check over time and alerts you on a change | Per check |

A small skill, `zaptoll-data`, tells the agent to look up the price first and to ask before larger spending.

## Cost

- 1 credit is $0.001. Most tools cost $0.002 to $0.05 a run. A few cost more, and the catalog shows every price.
- Every run through the seven data tools must state the most it may spend (`max_credits`).
- Failed or empty results are free.
- Current prices and free credit: [zaptoll.com/pricing](https://zaptoll.com/pricing).

## Your data and your key

- The plugin has no code that runs on your computer. It connects to `https://zaptoll.com/mcp/lite`.
- Your key is sent only to that address. Keep it in the plugin's settings, never in a file you commit.
- What you put into a tool goes to ZapToll and to the data source or seller behind that tool. See the [privacy policy](https://zaptoll.com/privacy) and [terms](https://zaptoll.com/terms).

## Help

[Docs](https://zaptoll.com/docs) · support@zaptoll.com

Made by Northwest Enterprises Inc. The files in this repository are under the [MIT license](LICENSE). The ZapToll service has its own [terms](https://zaptoll.com/terms).
