# Meta catalog

For Facebook and Instagram shops. CSV, comma-delimited.

| File | Output |
|---|---|
| `meta-catalog.xml` | `/meta-catalog.csv` |
| `meta-catalog-data-builder.xml` | `/meta-catalog.csv`, with a Data Builder field `meta_catalog_data` |

## Register the feed

In Commerce Manager, open the catalog, then **Data sources > Add items > Data feed**, and schedule `https://www.your-domain.com/meta-catalog.csv` daily.

## Fields

Meta requires id, title, description, availability, condition, price, link, image_link and brand (or gtin or mpn).

| Column | Source | Notes |
|---|---|---|
| id | Product Code | |
| title | Name | |
| description | Description | strip HTML |
| availability | Availability | `in stock` or `out of stock`, the spelling Meta expects |
| condition | Constant `new` | |
| price | Price | `15.90 USD` |
| sale_price | Sale Price | Left out when there's no discount |
| link | Product URL | |
| image_link | Main Image | |
| additional_image_link | Additional Images | |
| brand | `brand` custom field | Change to your field |
| item_group_id | Item Group ID | |
| color, size, material, pattern | Attributes | Left out when the product has none |
| product_type | Category Path | |
