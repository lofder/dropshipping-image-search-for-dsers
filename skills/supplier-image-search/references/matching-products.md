# Matching products from a picture

## Getting a picture link

DSers searches with a link that opens the picture itself, begins with http or https, and opens for anyone without signing in.

- **A store or marketplace page in a browser.** Right-click the main product picture and copy the image address; the wording of the menu item differs between browsers. On a phone, press and hold the picture and choose to copy it or open it on its own; the address of the picture is then its link.
- **A supplier listing.** `DSers:get_supplier_product` returns the listing's picture links, and every search result carries its main picture link.
- **A screenshot or a photo on the user's device.** It has no link. Search by keyword, choose the matching result, and search by image with that result's picture link.

Links that usually cannot be read: a link to a page, a link that needs a sign-in such as a private drive or a chat app, a temporary link from a social app or an ad library that has expired, and a picture that the site serves only to its own pages.

## When an image search returns nothing

Work through these in order, and tell the user which one applied.

1. The link is a page, not a picture. Get the picture's own address.
2. The picture is not public. Ask the user to open the link in a private browser window: if the picture does not show there, DSers cannot read it either.
3. The picture is public and still nothing came back. Search by keyword, choose the result that matches, and search by image with that result's picture link.
4. A keyword search finds nothing that matches either. Try the name other sellers use for the product, then say that DSers returned no look-alike for this picture and these keywords. That is still not proof that no supplier exists.

## Same item or look-alike

Two listings are the same item when all of these agree:

- **Type and form**: what the product is and how it is built.
- **Key figures**: size, capacity, power, weight, or length, whichever the product is sold by.
- **What is in the package**: piece count, accessories, and the version, such as with or without a remote, or USB or battery powered.
- **Options**: the variants offered, such as the same sizes or the same set of colors.

Use three labels, and say what the label rests on:

- **Same item**: type, key figures, package, and options agree.
- **Probably the same**: nothing disagrees, but DSers did not return a figure that would settle it. Name the figure.
- **Similar**: something differs. Say what.

What the data is worth as evidence:

- Titles on supplier platforms are lists of search words. A shared word is weak evidence; a figure that differs, such as 16 colors against 1 color, is strong evidence.
- Sets against single pieces, sizes sold under one headline price, and versions with different power or accessories are the usual reasons two look-alikes are not the same item.
- A price far below the group is more often a smaller size, a part, or a lower specification than a bargain.
- DSers returns different figures for different supplier platforms. A rating or an order count that is missing is unknown, not zero.
- A brand name or logo on the picture means the original may be a branded product. A supplier listing without the brand is a different product, and one with it needs the brand owner's permission to sell; see [rules.md](rules.md).

## Confirming with the user

A match judged from titles and prices can be wrong. Give the product link of each candidate and ask the user to open the one you recommend and compare its pictures. Once the user confirms a product as the match, treat it as the reference: its picture is the one to search with, and its figures are the ones the others are compared against.
