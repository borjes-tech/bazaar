# Bazaar: commerce plugin

Online store for Aether. Depends on `website_builder` (see
`../website_builder/DESIGN.md`) for the public site.

Status: placeholder, nothing built.

## Plan
- Bazaar owns products, categories, carts and orders.
- It adds section types to the website builder: product grid, product
  detail, category list, cart, checkout.
- Shopper actions (`add_to_cart`, `place_order`) are Bazaar's own
  `public_functions`. Payments go through a bridge.
- It supplies title, meta and Product JSON-LD for SEO.

## Open
- How a plugin registers section types in another (unverified).
- Cart state on the isolated site origin (own token cookie).
- Checkout runs on a kernel-controlled page, not author content.
