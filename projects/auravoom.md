# AuraVoom

**Headless Shopify storefront for room décor**

I built a storefront for shoppers who may start with a room or a style in mind. Someone looking for warmer lighting can browse a lighting collection, while someone still deciding on a direction can start with a style quiz.

![AuraVoom’s style selector with Cozy Core selected alongside Desk Setup, Wall Decor, and Warm Minimal](../images/auravoom.jpg)

## Storefront design

The custom frontend controls the collection pages, product browsing, and cart interface. Shopify supplies the commerce backend and hosted checkout. That split lets the storefront organize products around how someone shops for a room while handing the transaction to Shopify.

One subtle product-page bug appears when a shopper switches variants quickly. The image requested for the first selection can arrive after the image for the second. The JavaScript keeps track of the current selection, ignores stale responses, and caches each variant’s images for repeat visits within the page.

[Explore AuraVoom](https://www.auravoom.com/) · [Browse the catalog](https://www.auravoom.com/collection/all-products/) · [Décor guides](https://www.auravoom.com/decor-guides/)

[All projects](../README.md)
