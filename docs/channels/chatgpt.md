# ChatGPT product feed

Uses OpenAI's commerce product feed field names. CSV, comma-delimited.

| File | Output |
|---|---|
| `chatgpt-product-feed.xml` | `/chatgpt-product-feed.csv` |
| `chatgpt-product-feed-data-builder.xml` | `/chatgpt-product-feed.csv`, with a Data Builder field `chatgpt_product_feed_data` |

OpenAI accepts JSONL, CSV or TSV. These files write CSV, because Feed Builder's JSON output is a single array, which OpenAI's spec doesn't list.

## Register the feed

Register `https://www.your-domain.com/chatgpt-product-feed.csv` with OpenAI.

## Before importing

Replace `YOUR_STORE_NAME` in the `seller_name` constant, as well as the [steps every file needs](index.md#before-importing).

## Fields

Required by OpenAI: item_id, title, description, url, brand, seller_name, image_url, availability and price.

| Column | Source | Notes |
|---|---|---|
| item_id | Product Code | |
| title | Name | |
| description | Description | strip HTML |
| url | Product URL | Variant rows add `?Variant_ID=` |
| brand | `brand` custom field | Change to your field |
| seller_name | Constant | Your store name |
| image_url | Main Image | |
| additional_image_urls | Additional Images | |
| availability | Availability | `in_stock` or `out_of_stock` |
| price | Price | `79.99 USD` |
| sale_price | Sale Price | Left out when there's no discount |
| condition | Constant `new` | |
| group_id | Item Group ID | The product code on variant rows |
| color, size, material, pattern | Attributes | Left out when the product has none |
| listing_has_variations | Item Group ID | `true` on variant rows, `false` otherwise |
| variant_dict | (Variant Options) | The variant's options as JSON, for example `{"color":"Black","size":"10"}`. Empty on product rows. |
| product_category | Category Path | |

`listing_has_variations` uses conditional output: when Item Group ID is not empty, write `true`; otherwise write `false`.

OpenAI requires `variant_dict` on every variant row. Its keys are your attribute codes, so attributes coded `color` and `size` give `{"color":"Black","size":"10"}`. See [Variant options as JSON](../feed-builder/variants.md#variant-options-as-json).

## Feeds imported before 1.0.1

A ChatGPT feed imported with version 1.0.0 has no `variant_dict` column. Updating the module doesn't change existing feeds. To add the column, either:

- open the feed's Feed Fields tab, add a field with source **(Variant Options)** and output name `variant_dict`, and save; or
- import the updated `chatgpt-product-feed.xml` again. Its `Page_Update` replaces the feed's settings with the file's. The import reports that the feed and its tasks already exist; those lines can be ignored.

For the Data Builder version, also add `variant_dict` to the column line on the feed's Header tab, after `listing_has_variations`, and run the field's All Products task so the stored rows get the new column.
