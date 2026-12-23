# TAC-USA · BigCommerce storefront

A technology catalogue built with **BigCommerce Stencil, Handlebars, CSS and JavaScript**. Shoppers can start with a product category or browse by manufacturer. Store editors can rearrange homepage promotions in Page Builder.

[View the storefront walkthrough](https://chigozieportfolio.com.ng/projects/tac-usa/) · [Desktop preview](meta/desktop.jpg) · [Mobile preview](meta/mobile.jpg)

<p align="center">
  <img width="54%" src="meta/desktop.jpg" alt="TAC-USA desktop storefront with category navigation and product promotions">
  <img width="22%" src="meta/mobile.jpg" alt="Mobile storefront with a compact header and product carousel">
</p>

## What can the store team change?

The homepage separates promotions that change frequently from the navigation and layout shared across the store. That lets an editor reorder a promotional row without changing the header on every product page.

| Store task | Where it happens | Source |
| --- | --- | --- |
| Add, hide or reorder homepage widgets | Page Builder, in the `pb_home` region | [Homepage template](templates/pages/home.html) |
| Adjust shared header and footer settings | Theme Editor | [Settings schema](schema.json) and [defaults](config.json) |
| Browse by category or manufacturer | Storefront navigation | [Category menu](templates/components/common/category-mega-items.html) and [brand catalogue](templates/components/common/tac-brand-catalog.html) |
| Search and inspect product details | BigCommerce catalogue | [Search](templates/pages/search.html), [category](templates/pages/category.html) and [product](templates/pages/product.html) templates |

## Follow a homepage promotion through the code

1. Start in the [base layout](templates/layout/base.html) to see where shared page elements are assembled.
2. Find `pb_home` in the [homepage template](templates/pages/home.html). BigCommerce inserts the configured widgets here.
3. Search for `initPromoCarousels` in [theme.js](assets/js/theme.js) to see how a promotional rail adapts to the viewport.
4. Compare the desktop and mobile previews above. Check the spacing around the rail and how much of the next product is visible.

## Preview with a development store

This repository contains the theme source for a test storefront. Product data, widget placements and store credentials are separate. A fresh store will look different until those are configured.

For a local preview, use a compatible Node.js environment and the BigCommerce Stencil CLI. In an authorised development store setup, initialise your local configuration with `stencil init`, then run `npm start` from the theme root. Keep local configuration and access tokens out of Git.

**Public repository limits.** Several commands in [package.json](package.json) reference a `scripts/` directory that is absent from this snapshot. The custom checks, bundling, migration and deployment commands depend on those files. Review the rendered storefront at desktop and mobile widths before shipping changes.

[Maduba Chigozie Emmanuel](https://chigozieportfolio.com.ng/) · [Discuss a storefront project](https://chigozieportfolio.com.ng/contact/)
