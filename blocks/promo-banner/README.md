# Promo Banner

Displays a grid of featured products fetched from the Commerce Services catalog GraphQL API, filtered by a category.

## Authoring

Add a **Promo Banner** block to a page with the following configuration rows:

| Field | Description | Required |
|---|---|---|
| `Category ID` | Numeric category ID to filter products by | One of these two is required |
| `URL Path` | Category URL path (e.g. `gear/bags`) — takes precedence over Category ID | One of these two is required |
| `Heading` | Section heading displayed above the product grid | No (defaults to `Featured Products`) |
| `Max Products` | Maximum number of products to display | No (defaults to `4`) |

## Configuration Options

- **`url-path`** — Category URL path. Preferred over `category-id` when both are provided.
- **`category-id`** — Numeric ID of the category in the catalog.
- **`heading`** — Text rendered in the `<h2>` above the product grid.
- **`max-products`** — Integer cap on how many product cards are rendered. Falls back to `4` if missing or non-numeric.

## Behavior

1. On decoration the block immediately renders a loading state.
2. A `productSearch` GraphQL query is sent to the Commerce Services endpoint filtered by the configured category.
3. Each product is rendered as a linked card containing: product image, name, and lowest final price (simple price or minimum of a price range for complex products).
4. Clicking a card navigates to the product detail page via `getProductLink`.

## Error Handling

- If neither `category-id` nor `url-path` is configured, the grid is replaced with an instructional message.
- If the GraphQL query returns zero items, a "No products found." message is shown.
- If the request fails (network error or GraphQL errors), the error is logged to the console and a "Unable to load products." message is shown to the user.
