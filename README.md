# Dropshipping Image Search for DSers

Reverse image search for dropshipping suppliers: give Claude a product picture link from a competitor's store, a marketplace, or an ad, or an AliExpress listing, and DSers finds the same item on AliExpress, 1688, and Alibaba, sorts out look-alikes, and compares cost and shipping to your market.

You see a product selling in another store, on a marketplace, or in an ad, and the question is who supplies it and what it costs. A keyword search on a supplier site returns pages of look-alikes; the picture is the faster way in. This plugin runs that search in one Claude conversation, with your own DSers account and live supplier data:

- **Search by picture**: give Claude the link of a product picture, and DSers image search returns the look-alikes from AliExpress, 1688, and Alibaba.com in one pass.
- **Start from a listing**: give an AliExpress, 1688, or Alibaba.com product link, and Claude searches with that listing's own picture for other suppliers of the same item.
- **Same item or look-alike**: Claude sorts the results into the same item, probably the same, and similar, says what differs, and links every candidate so you can open the listing and check its pictures.
- **Cost delivered**: supplier cost, shipping cost and delivery time to your buyers' country, ratings, and orders side by side, with a recommendation and a backup.
- **Into DSers**: after you agree in the chat, the product you choose is added to your DSers Import List.

DSers searches from a public image link, so a picture pasted into the chat cannot be sent to it. For a pasted picture or a screenshot, Claude searches by keyword from what it sees, picks the closest result, searches again with that result's picture, and tells you which listing it started from, so you can correct a wrong start. For a link to a product page, Claude needs the address of the picture itself: when it cannot take it from the page, it starts from the product's name and asks you to copy the image address.

Before Claude changes anything in DSers or in your store, it shows what will change and waits for you to agree in the chat.

This plugin is not an official DSers release: the official DSers listing in the Claude directory is the [DSers connector](https://claude.ai/directory/dsers). It connects to [DSers MCP](#dsers-mcp), the official MCP server from DSers, and three reference files of its skill come from the [DSers plugin](https://github.com/dsers/claude-dsers-plugin), used under its MIT license.

## What's included

- **DSers MCP**: a connection to `https://ai.dsers.com/mcp`, the same server as the [DSers connector in the Claude directory](https://claude.ai/directory/dsers). You sign in to DSers with OAuth.
- **Skill**:

| Skill | What it helps with |
| --- | --- |
| supplier-image-search | Suppliers of a product from its picture or link: image search across supplier platforms, same item or look-alike, cost and shipping compared, and the chosen product added to the Import List |

The DSers connection also gives Claude the DSers tools for the rest of a dropship store's daily work, such as product research, editing and publishing listings, supplier mapping, orders, and tracking. This plugin adds a skill only for finding suppliers from a picture or a link.

## Try it

- "Here is the picture of a product I want to sell: [image link]. Who supplies it, and what does it cost delivered to the US?"
- "Is anyone selling this exact item cheaper? [AliExpress product link]"
- "I saw this in another store: [product page link]. Find the same product on AliExpress, 1688, or Alibaba."
- With a picture attached: "Where can I source this?"

## Install

**Claude (web, desktop, and Cowork)**: once the plugin is listed in the Claude directory, open Customize → Plugins, search for Dropshipping Image Search for DSers, and add it. Then connect DSers from the plugin's Connectors tab and sign in to DSers. On Team and Enterprise plans, an owner may need to add the plugin for the organization first.

**Claude Code**: run `/plugin install dropshipping-image-search-for-dsers --marketplace lofder/dropshipping-image-search-for-dsers`.

On Claude Code versions before 2.1.275, run `/plugin marketplace add lofder/dropshipping-image-search-for-dsers` first, then `/plugin install dropshipping-image-search-for-dsers@dropshipping-image-search-for-dsers`.

Then run `/mcp`, select the DSers server, and sign in to DSers in the browser window that opens.

You never paste a password or API key into Claude. Check the connection with a read-only request:

> Show my DSers plan and list my connected stores. Do not make any changes.

## Requirements

- A DSers account. [Sign up](https://accounts.dsers.com/accounts/register?utm_source=claude_plugin&utm_medium=ai_assistant&utm_campaign=dsers_image_search&utm_content=readme)
- A DSers Advanced, Pro, or Enterprise plan. These plans include MCP Connection; Basic does not ([DSers MCP documentation](https://www.dsers.com/en/mcp-server), [DSers pricing page](https://www.dsers.com/pricing)).
- At least one Shopify or Wix store connected in DSers.

## Stores and suppliers

From the [DSers integrations page](https://www.dsers.com/en/integration):

- **Sales channels**: DSers supports Shopify, Wix, WooCommerce, eBay, TikTok Shop, Amazon, Walmart, Big Cartel, Jumpseller, Cartpanda, Square, Ecwid, BigCommerce, Squarespace, SHOPLINE, LPQV, Magento, Genstore.ai, and CSV workflows. Check the channel list inside DSers for the latest availability.
- **Sourcing**: DSers supports sourcing workflows for AliExpress, Alibaba.com, 1688, and the DSers Verified Agent Network.

DSers MCP needs at least one Shopify or Wix store connected in DSers ([DSers MCP documentation](https://www.dsers.com/en/mcp-server)).

## About DSers

From the [DSers listing in the Claude directory](https://claude.ai/directory/dsers):

DSers is an ecommerce platform founded in 2018 that helps sellers spend less time on repetitive operations and more time building their business — supporting dropshipping and wholesale through connected sourcing, automation, and fulfillment workflows. As an official Alibaba Group partner, DSers supports 10M+ dropshippers, with 100M+ SKUs in the product pool and 300M+ orders processed. DSers supports sourcing across AliExpress, 1688.com, Alibaba.com, and the DSers Agent Network, giving sellers transparent options as their sourcing needs evolve.

Technology should understand more, automate more, and stay dependable—so people can focus on judgment, creativity, relationships, and growth. [More about DSers](https://www.dsers.com/en/about-us)

## DSers MCP

From the same listing:

DSers MCP is the official MCP server from DSers for AI-powered dropshipping automation. Connect Claude to DSers and move from product discovery to listings, store operations, orders, fulfillment, and delivery tracking — all in one conversation.

What you can do with DSers MCP:

- **Discover products and logistics**: Search by keyword or image, inspect supplier products, compare logistics by country, and monitor supplier-product changes.
- **Build and optimize import drafts**: Create import-list products, then edit content, images, options, variants, prices, organization, and categories before launch.
- **Configure stores and publish**: Connect or reauthorize stores, create Shopify shipping profiles, resolve logistics choices, and publish through tracked jobs.
- **Operate catalogs and mappings**: Inspect live products, update price or stock, import store products, and manage Basic, Advanced, or AI-assisted supplier mappings.
- **Run orders and supplier fulfillment**: Validate addresses, update order details, and place or cancel supplier orders.
- **Control tracking and buyer updates**: Inspect package events, refresh supplier tracking, synchronize or replace store tracking numbers, and send buyer notifications.

DSers MCP works alongside the DSers dashboard. [DSers MCP documentation](https://www.dsers.com/en/mcp-server)

## Data, network, and approvals

- The plugin contains one skill and a connection to `https://ai.dsers.com/mcp`. It has no scripts, hooks, agents, or background processes.
- The plugin sends nothing to its publisher: it has no analytics, telemetry, or server of its own.
- When DSers is connected, Claude sends requests to DSers under your DSers sign-in, and DSers processes that data under its [privacy policy](https://www.dsers.com/en/privacy).
- Requests through this plugin's DSers connection carry one extra header, `X-Plugin-Source: dropshipping-image-search-for-dsers@0.1.0`, so DSers can tell which plugin a connection came from. The value is fixed and does not change with later versions. The header contains nothing about you, your store, or your conversations.
- The DSers connection gives Claude all DSers tools, including write operations such as placing supplier orders, changing prices, and publishing listings. The skill in this plugin makes one kind of change: adding products to your Import List. It asks for your agreement in the chat first. Claude's own tool permission prompts still apply.

## Troubleshooting

- **No DSers tools**: in Claude Code, run `/mcp` and check that the DSers server is connected; sign in if it asks. In the Claude apps, check that DSers is connected under Customize → Connectors.
- **Plan or permission errors**: Claude reports the message DSers returns. If it says your plan does not include MCP Connection, see the [DSers pricing page](https://www.dsers.com/pricing).
- **Wrong DSers account**: disconnect DSers, sign out of DSers in the browser, then connect again and sign in with the account you want.

## Remove

- **Claude Code**: `/plugin uninstall dropshipping-image-search-for-dsers@dropshipping-image-search-for-dsers`
- **Claude apps**: remove the plugin under Customize → Plugins and disconnect DSers under Customize → Connectors.

## Support

- DSers account, plan, and DSers MCP questions: [DSers Help Center](https://help.dsers.com/) or support@dserspro.com
- Plugin issues: [GitHub Issues](https://github.com/lofder/dropshipping-image-search-for-dsers/issues)

## License

[MIT](LICENSE)
