---
name: supplier-image-search
description: "Finds the suppliers of one specific product the user already has in mind, starting from its picture, its link, or a description of it, with live DSers supplier data: runs DSers image search across the supplier platforms connected to DSers, such as AliExpress, 1688, and Alibaba, separates the same item from look-alikes, compares cost, shipping and delivery time to the seller's market, ratings, and orders, and adds the chosen product to the DSers Import List. Use whenever the user shares a product picture, a screenshot, an image link, a product page from another store, a marketplace, or an ad, or an AliExpress, 1688, or Alibaba listing, or describes a specific product they saw, and asks who sells it, where to source it, whether the same item is cheaper elsewhere, or for an image search or reverse image search for a supplier, and before saying that a picture cannot be searched. Not for product ideas when the user has no specific product, or for changing the supplier of a product already in the user's store."
license: MIT
compatibility: "Requires the DSers connector and a DSers plan that includes MCP Connection."
metadata:
  author: lofder
  version: "0.1.0"
---

# Supplier image search

From one product the user already has, as a picture or a link, to the suppliers that sell the same item, with real cost and shipping to the user's market.

## Ground rules

- Tools named `DSers:…` come from the DSers connector. Use them for anything in the user's DSers account, even when another connector has a tool with a similar name. If no DSers tools are available, or one returns an error, follow [references/working-with-dsers.md](references/working-with-dsers.md).
- Each tool's description gives its inputs, limits, and confirmation rules. Follow it; this skill adds the order of steps and what to show the user.
- Report only what DSers tools returned in this conversation. Label anything you estimate or calculate. Never invent an ID, price, stock level, status, or result.
- Before any change in DSers or in a store, show exactly what will change and wait for the user to agree in the chat. An app permission prompt is not that agreement.
- Reading changes nothing, so make the reads a task needs without asking. Then ask for every decision the user has to make in one reply, with the options you found and the one you recommend.
- Send each change once. If the outcome is unclear, read the current state again instead of resending.
- The user works in Claude, not in DSers. Never say you opened a page or clicked anything in DSers; give a link when the user has to finish a step there.

## Tools

| Step | Tool | Use |
|---|---|---|
| Image search | `DSers:search_supplier_products` | Supplier products that look like a picture, from a public image link in `image_url`; also search by keyword |
| Supplier listing | `DSers:get_supplier_product` | A known supplier product's picture links, variants, stock, and prices |
| Shipping | `DSers:batch_quote_supplier_freight`, `DSers:list_supplier_product_shipping_methods_and_cost` | Shipping methods, cost, and time to a country, for up to 10 products at once or for one |
| Detail | `DSers:batch_get_supplier_products` | Variants, stock, and prices of the finalists; up to 10 products from one supplier platform per call |
| Countries | `DSers:list_supported_countries` | Country codes |
| Import | `DSers:create_pre_publish_products` | Add 1–10 chosen products to the Import List |
| Context | `DSers:list_stores` | The store's country, the connected supplier platforms, and their IDs |

## How DSers image search behaves

- `image_url` takes a link that opens the picture itself and that anyone can open without signing in. DSers fetches the picture from that link.
- A picture pasted or uploaded into the chat has no link, so DSers cannot receive it. A link to a product page is not a picture either.
- When DSers cannot read the picture, the search still succeeds and returns no products, without an error. An empty image search says nothing about whether suppliers exist.
- Results are look-alikes ranked by visual similarity: a short list from each supplier platform the account can see. Some are the same item; others only resemble it.
- Image searches count toward a daily limit on the account. One search per product is normally enough.

## Workflow

The market is the country most of the user's customers are in. Use the one the user names; otherwise default to the store's country from `DSers:list_stores` and say so.

### 1. Turn what the user gave into a picture link

- **An image link.** Use it as it is.
- **A supplier listing**: an AliExpress, 1688, or Alibaba link or product ID. Read it with `DSers:get_supplier_product`. The product ID is the number in the link; the supplier platform ID comes from the supplier apps in `DSers:list_stores`. Its `supplier_product_main_image_url` is the picture to search with, and its cost and shipping are what the other suppliers have to beat.
- **A product page** on another store, a marketplace, or an ad library. The page link is not a picture, so do not send it as `image_url`. If this conversation has a tool that opens web pages, open the page and take the address of the main product picture and the product's name. If it has none, or the page does not open, the product's name is still enough to start: take it from the user's words or from the link, continue as in the next case, and in the same reply ask for the picture's address (right-click or press and hold the picture, then copy the image address), which gives a surer match.
- **A picture in the chat, a name, or a description.** There is no picture link yet, so get one from DSers. Search by keyword: the product type plus the two or three features that set it apart, such as shape, function, or material, without colors or sales words. Then:
  - When you have seen the picture or have a specific description, choose the result closest to it, take its `supplier_product_main_image_url` as the picture to search with, and go on to step 2 without waiting for the user to confirm. The choice does not have to be certain: the search by picture returns that listing's look-alikes from every platform, which is the list the user needs to pick from, while a keyword search depends on how each listing is worded and often answers from one supplier platform only. Name the listing you searched with and give its link, so the user can correct a wrong start.
  - When all you have is a general name, such as the words in a page link, and the results are different kinds of product, do not search by a guess. Show the closest few with what tells them apart, and ask for the picture's address or the detail that settles it.

### 2. Search by the picture

1. Call `DSers:search_supplier_products` with `image_url` and with `ship_to` set to the market country. Leave the supplier platform out, so every connected platform answers.
2. If no products come back, DSers most likely could not read the picture: the link needs a sign-in, has expired, blocks outside access, or leads to a page. Say so. Do not conclude that nobody supplies the product. Continue by keyword when you know what the product is, and ask for another picture link either way; see [references/matching-products.md](references/matching-products.md).
3. If DSers returns a limit error, report its message: the account has used its image searches for now. Continue by keyword, and say that a keyword search returns a different list than a search by picture.
4. Search again only for a different picture, or with one `supplier_platform_id` when the user wants more results from that platform.

### 3. Separate the same item from look-alikes

For each result worth showing, decide whether it is the same item, probably the same, or only similar, and say what differs. Judge from what DSers returned: the product type, size, capacity, power, piece count, and model words in the title; the number of variants; and the price next to the others. Compare the pictures too when you can view them; when you cannot, say that you judged from titles and prices, so the user knows to check the pictures on each listing. A price far below the rest is more often a smaller size, a part, or a lower specification than a bargain, so check before calling it cheaper. The criteria and warning signs are in [references/matching-products.md](references/matching-products.md).

### 4. Compare what each one costs delivered

1. Shortlist up to five candidates that are the same item, from more than one supplier platform when the results allow. Include the user's own listing when they gave one. Take the shortlist from the search by picture. A keyword list is not ready to compare: it is not ranked by likeness and usually covers one supplier platform. If step 2 has not run and you are not waiting for the user's answer, run it now with the main picture of the closest keyword result.
2. Get shipping to the market country for the shortlist with `DSers:batch_quote_supplier_freight`, or `DSers:list_supplier_product_shipping_methods_and_cost` for one product. An empty quote list means DSers returned no quote, not free shipping.
3. Search results already carry each product's price range and, for some platforms, rating, orders, and one shipping figure. When a price is a range and the answer depends on the variant, read the finalists with `DSers:batch_get_supplier_products`, one call per supplier platform. Product detail reads count toward a daily limit as well, so read the finalists, not every result.
4. Show the comparison as in [references/comparing-suppliers.md](references/comparing-suppliers.md), with one more column that says how well each candidate matches. Recommend one with the reason and the trade-off, and name a backup.
5. Give every candidate you show the product link DSers returned for it, so the user can open the listing and check its pictures. When the picture you searched with came from a keyword result, say which listing it was.

### 5. Offer the next step

Offer to add the chosen products to the Import List, where products wait in DSers to be edited and priced before they are published to a store.

1. Show the products to add, with supplier and price. Mention the language and destination country DSers will use for them: adding a language other than English changes the account's import languages, and each language counts toward the plan's language limit.
2. After agreement, call `DSers:create_pre_publish_products` with up to 10 products.
3. Report each product as added or failed, with the reason. A product that already has an Import List record fails; that is not an error to retry.
4. Next steps: clean up titles and variants in the Import List, then publish to a store, where the store's pricing rule can apply. Offer to continue with the DSers tools.

## Guardrails

- An empty image search is not proof that no supplier exists. Say what was searched and what came back.
- Do not present a look-alike as the same item. When the match is uncertain, say what would settle it.
- Use the links DSers returned. Never build a picture link or a product link from an ID.
- Compare only values DSers returned, in one currency. Mark missing values as unknown; do not fill them from memory or the web.
- A supplier price does not include shipping. Never present it as landed cost.
- A picture from another store is for searching only. The listing the user publishes should use the supplier's pictures or the user's own.
- Point out products that need extra care before selling: branded goods, children's products, batteries, liquids, powders, and magnets; see [references/rules.md](references/rules.md).
- This skill finds and compares suppliers and adds products to the Import List. Changing which supplier fulfils a product already in the store is a supplier mapping change in DSers: say so, and offer to continue with the DSers mapping tools, following their descriptions.

## References

- [references/matching-products.md](references/matching-products.md): getting a picture link, what to do when an image search returns nothing, and telling the same item from a look-alike.
- [references/comparing-suppliers.md](references/comparing-suppliers.md): what to compare, warning signs, and the comparison table.
- [references/rules.md](references/rules.md): product safety and shipping restrictions, duties on US parcels, with official sources.
- [references/working-with-dsers.md](references/working-with-dsers.md): connecting DSers, errors, tasks, stores and currencies.
