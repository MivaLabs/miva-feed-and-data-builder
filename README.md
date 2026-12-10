# MivaLabs Feed Builder

A Miva Merchant module for building product feeds without writing templates. Pick the products, map store fields to the columns a channel expects, preview the output, and Miva saves the file on a schedule.

Built by MivaLabs at Miva, Inc.

## What it does

Feed Builder adds a feed type under **Marketing > Feeds**. Each feed is set up on a point-and-click page: choose products by category, price group or availability, add conditions, map fields, and preview the first rows before saving.

- Feeds are written as CSV (comma, tab or pipe), JSON or XML, with your own header and footer text.
- Each variant can be its own row with its own code and price, grouped by the parent product's code.
- Image paths become full URLs, prices carry the currency code (`15.90 USD`), sale prices come from price group discounts, and availability comes from inventory.
- The channel files in `provisioning/` set up a complete feed in one import.

Data Builder is for large catalogs. It stores each product's and variant's finished feed row and recomputes only the products that change, so a feed of tens of thousands of rows builds in seconds instead of minutes.

## Troubleshooting

If creating an order fails with "MvDO: Unable to find function 'Module_Notify_Product_OutOfStock'", the store has 1.0.2 or earlier. Update to 1.0.3.

## Supported channels

| Channel | Feed Builder | With Data Builder | Output file |
|---|---|---|---|
| Google Merchant Center (XML) | `google-merchant-center.xml` | | `/google-merchant-center.xml` |
| Google Merchant Center (tab-delimited) | `google-merchant-center-tab.xml` | `google-merchant-center-tab-data-builder.xml` | `/google-merchant-center.txt` |
| Microsoft Merchant Center (XML) | `microsoft-merchant-center.xml` | | `/microsoft-merchant-center.xml` |
| Microsoft Merchant Center (tab-delimited) | `microsoft-merchant-center-tab.xml` | `microsoft-merchant-center-tab-data-builder.xml` | `/microsoft-merchant-center.txt` |
| Meta (Facebook and Instagram) | `meta-catalog.xml` | `meta-catalog-data-builder.xml` | `/meta-catalog.csv` |
| Pinterest | `pinterest-catalog.xml` | `pinterest-catalog-data-builder.xml` | `/pinterest-catalog.csv` |
| ChatGPT (OpenAI product feed) | `chatgpt-product-feed.xml` | `chatgpt-product-feed-data-builder.xml` | `/chatgpt-product-feed.csv` |

`google-merchant-custom-fields.xml` creates the product custom fields Google and Microsoft read: brand, gtin, mpn, identifier_exists, gender, age_group and google_product_category.

Start with the Feed Builder file. Use the Data Builder file when the catalog reaches tens of thousands of products or variants, or when the feed takes too long to build.

## Requirements

- Miva Merchant. Built and tested on 26.03.
- Admin access to upload modules and import provisioning files.

## Install

1. Download `mivalabsfeedbuilder_1.0.3.mvc` from this repository.
2. In the admin, go to **Settings > Domain Settings > Modules**, click **Add Module** and upload the file.
3. Go to **Settings > Modules**, search for MivaLabs Feed Builder and click **Install**.

After installing:

- **Marketing > Feeds > Add Feed** lists **MivaLabs Feed Builder** as a feed type.
- **Settings > Utilities** has a **MivaLabs Data Builder** tab.
- A disabled scheduled task, "Regenerate Queued Feed Builder Feeds", is added.

The install creates five tables in the store: `FeedBuilderRegistry` and `FeedBuilderQueue` for feeds, and `FeedDataFieldRegistry`, `FeedData` and `FeedDataQueue` for Data Builder.

## Set up a channel feed

1. Open the channel's file from `provisioning/` in a text editor and change:
   - `YOUR_STORE_CODE` to your store code.
   - `source="brand"` to your brand custom field, if it isn't coded `brand`.
   - The attribute codes, if your store doesn't use `color`, `size`, `material` and `pattern`.
   - For ChatGPT, `YOUR_STORE_NAME` to your store name.

   The comment at the top of each file lists every setting to check.
2. For Google or Microsoft, import `google-merchant-custom-fields.xml` first, or point the file at fields you already have.
3. Go to **Data Management > Import > XML Provisioning** and import the file.
4. For a `-data-builder.xml` file, run its **Rebuild ... (All Products)** scheduled task once and wait for the **Update ... (Queued Products)** task to finish.
5. Run the feed with **Process Now** under **Marketing > Feeds**, open `https://www.your-domain.com/<output file>` to check it, and register that URL with the channel.

Each feed rebuilds nightly at 2:00 and shortly after product, stock, variant or image changes.

## Build your own feed

1. Go to **Marketing > Feeds**, click **Add Feed**, choose **MivaLabs Feed Builder**, and give the feed a code, a name and a file name.
2. Click **Edit Feed Builder**.
3. On the **Source** tab, choose the products and turn on variants if the channel lists each size or color separately.
4. On the **Feed Fields** tab, add a row for each column: pick the store field, type the column name, and choose a transform such as strip HTML.
5. Check the **Preview** tab, then save and click **Process Now**.

## Update

1. Go to **Settings > Domain Settings > Modules** and open MivaLabs Feed Builder.
2. Upload the new `.mvc` and click **Update**.

Feeds, Data Builder fields, stored rows and scheduled tasks are kept.

## Uninstall

1. Delete the module's feeds under **Marketing > Feeds** and their scheduled tasks under **Settings > Store Settings > Scheduled Tasks**.
2. Uninstall MivaLabs Feed Builder under **Settings > Modules**. This deletes its tables, settings and stored rows, so export anything you want to keep first.
3. Delete the module under **Settings > Domain Settings > Modules**.

## Versions

| Version | Changes |
|---|---|
| 1.0.3 | Fixes orders failing with "Unable to find function 'Module_Notify_Product_OutOfStock'" when an order takes a product out of stock or to its low-stock level. |
| 1.0.2 | Conditions are checked against each variant, so products priced at 0 with prices on their options keep their variants. Image URLs are encoded. Strip HTML removes HTML comments and decodes entities such as `&nbsp;`. A variant part shared by two products gets a unique item id under each. |
| 1.0.1 | Adds the (Variant Options) source for the ChatGPT feed's `variant_dict` column. |
| 1.0.0 | First release. |

## Files

| File | Contents |
|---|---|
| `mivalabsfeedbuilder_1.0.3.mvc` | The module. Upload this one. |
| `mivalabsfeedbuilder_1.0.3.mv` | Source code |
| `provisioning/` | Ready-made channel feed files |
| `LICENSE` | MIT license |

## Troubleshooting

If creating an order fails with "MvDO: Unable to find function 'Module_Notify_Product_OutOfStock'", the store has 1.0.2 or earlier. Update to 1.0.3.

## Support

Open an issue on this repository with your Miva version, the channel and what you expected to see.

## License

MIT. See [LICENSE](LICENSE).
