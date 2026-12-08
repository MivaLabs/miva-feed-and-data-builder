# Variants

Channels such as Google list each size and color as its own item, grouped by `item_group_id`. Turn on **Include product variants as separate feed rows** on the [Source tab](source.md) to do this.

## What a variant row contains

A product with variants writes one row per variant. A product without variants writes one row as usual.

Each variant row starts as a copy of its product, then takes these values from the variant:

| Field | Variant row value |
|---|---|
| code | The variant part's product code. A part shared with another product can get a suffix; see [Parts shared by several products](#parts-shared-by-several-products). |
| sku | The part's SKU, or its code when the SKU is blank |
| name | The product name followed by the option names, for example `T-Shirt (Red, M)` |
| price, cost, weight | Worked out by Miva for the variant, using the product's variant pricing setting |
| item_group_id | The product's code |
| product_url | The product's URL with `Variant_ID=<id>` added, so the product page opens with that variant selected |
| in_stock, inventory_count | From the variant's parts. In stock only if every part has enough stock for its quantity. |
| description and custom fields | The part's value when it has one, otherwise the product's |
| Main Image, Additional Images | The part's images when it has them, otherwise the product's |
| shipping dimensions | The part's shipping rules, otherwise the product's |
| attribute columns | The variant's option for each attribute (below) |

Everything else, such as the link, active flag and taxable flag, comes from the product.

Conditions on the Source tab are checked against each variant row, with the variant's own code, price and stock. A variant that doesn't match is left out, and a product whose variants all fail writes no rows. Before 1.0.2 conditions were checked against the product, so a product priced at 0 with its prices on its options lost every variant to "Price greater than 0".

## Color, size and other attributes

Every attribute code in the store appears in the field list as "Attribute: <prompt>". Map it to a column to write each variant's option.

The value is the option's prompt, the text shoppers see, such as `Red` or `38`. When the prompt is blank, the option code is used.

Example: a T-shirt with Color (Red, Blue) and Size (S, M) gives:

| id | item_group_id | color | size |
|---|---|---|---|
| TEE-RED-S | TEE | Red | S |
| TEE-RED-M | TEE | Red | M |
| TEE-BLUE-S | TEE | Blue | S |
| TEE-BLUE-M | TEE | Blue | M |

The ready-made channel files map `color`, `size`, `material` and `pattern`. If your attributes use other codes, such as `colour` or `shoe_size`, change `source=` to your codes. Each column is left out of the row when the product has no such attribute.

## Variant options as JSON

Some channels want all of a variant's options in one column. OpenAI's ChatGPT feed calls it `variant_dict` and requires it on variant rows. Map the **(Variant Options)** source to that column.

On a variant row it writes a JSON object of attribute code to option, in the variant's attribute order:

| id | item_group_id | variant_dict |
|---|---|---|
| TEE-RED-S | TEE | `{"color":"Red","size":"S"}` |
| TEE-RED-M | TEE | `{"color":"Red","size":"M"}` |

- The keys are attribute codes, so name your attributes the way the channel expects, such as `color` and `size`.
- The values are option prompts, or option codes when the prompt is blank, the same as the attribute columns.
- A product row, or a variant with no options, gets an empty value.
- In a CSV the cell is quoted and its quotes doubled, as the CSV format requires. In a JSON feed it's a string holding the JSON object.

(Variant Options) was added in version 1.0.1.

## Parts shared by several products

Some stores use one part in two products, for example the same 70x90 cloth sold as a tablecloth and as a flat sheet. Channels reject a feed that has the same item id twice, so from 1.0.2:

- The product with the lowest id among the active products that use the part keeps the part's code.
- Under every other product the code gets a hyphen and that product's code, for example `TCB10MLPDB-BSB00MLPDB`.
- The SKU stays the part's SKU.

With Use Value as Feed, a Data Builder field stores one row per part, computed under the product that keeps the code. The feed writes that row under that product only, so a shared part is listed once.

## Links that open the variant

Variant rows link to the product page with `?Variant_ID=` added (or `&Variant_ID=` when the URL already has a query string), for example:

```text
https://www.example.com/sweatshirt.html?Variant_ID=18231
```

Miva selects that variant's options when the page opens.

## Variants with Data Builder

A Data Builder field with **Store a value for each variant** stores a row per variant. A Feed Builder feed with variants on and the field mapped as Use Value as Feed writes one line per variant from those stored rows. See [Use with Feed Builder](../data-builder/with-feed-builder.md).
