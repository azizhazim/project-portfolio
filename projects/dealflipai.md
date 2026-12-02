# DealFlipAI

**Marketplace research and listing preparation for web and iOS**

A used car priced well below similar listings might be a good buy, or its price might reflect mileage, condition, or a title issue. I built DealFlipAI to put those questions next to the price. A buyer can see a resale range, the inputs behind the score, and what to verify with the seller before making a trip.

![The DealFlipAI product walkthrough explaining the score of an example vehicle listing](../images/dealflip.jpg)

## From a listing to a decision

1. **Narrow the search.** A buyer saves a category, location, and budget. The dashboard carries the selected category into the next scan.
2. **Explain the estimate.** The valuation layer uses category-specific inputs. For a vehicle, year, trim, and mileage can change the estimate. The result shows a range and confidence alongside the asking price.
3. **Prepare the sale.** Seller Studio starts with item photos, helps compare asking prices, and produces a draft the seller can review.

The web app uses Python, Flask, SQLAlchemy, and JavaScript. The native iOS client uses SwiftUI. A browser regression test saves a dashboard category and checks both the visible search controls and the selection stored in the database. It also verifies that an invalid edit leaves the previous selection active.

[Interactive scoring walkthrough](https://dealflip.ai/#why-score) · [DealFlipAI](https://dealflip.ai/) · [App Store](https://apps.apple.com/us/app/dealflip-ai/id6756501597)

[All projects](../README.md)
