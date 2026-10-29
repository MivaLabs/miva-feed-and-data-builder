# Pinterest catalog

CSV, comma-delimited.

| File | Output |
|---|---|
| `pinterest-catalog.xml` | `/pinterest-catalog.csv` |
| `pinterest-catalog-data-builder.xml` | `/pinterest-catalog.csv`, with a Data Builder field `pinterest_catalog_data` |

## Register the feed

In Pinterest Business, open **Catalogs > Data sources > Add data source** and enter `https://www.your-domain.com/pinterest-catalog.csv`. Pinterest fetches the file about once a day.

## Fields

Pinterest requires id, title, description, link, image_link, price and availability. If any is missing, the whole feed fails.

| Column | Source | Notes |
|---|---|---|
| id | Product Code | |
| title | Name | |
| description | Description | strip HTML |
| link | Product URL | |
| image_link | Main Image | |
| additional_image_link | Additional Images | |
| price | Price | `15.90 USD` |
| sale_price | Sale Price | Left out when there's no discount |
| availability | Availability | `in stock` or `out of stock` |
| condition | Constant `new` | |
| brand | `brand` custom field | Change to your field |
| item_group_id | Item Group ID | |
| color, size, material, pattern | Attributes | Left out when the product has none |
| product_type | Category Path | |
