# Microsoft Merchant Center

Microsoft Merchant Center (Bing Shopping and Microsoft Copilot) reads the same formats as Google, so these files use the same fields as the [Google files](google.md).

| File | Format | Output |
|---|---|---|
| `microsoft-merchant-center.xml` | RSS 2.0 XML with the `g:` namespace | `/microsoft-merchant-center.xml` |
| `microsoft-merchant-center-tab.xml` | Tab-delimited text | `/microsoft-merchant-center.txt` |
| `microsoft-merchant-center-tab-data-builder.xml` | Tab-delimited text, with Data Builder | `/microsoft-merchant-center.txt` |

## Register the feed

In Microsoft Merchant Center, create a feed with a scheduled download from the file URL, for example `https://www.your-domain.com/microsoft-merchant-center.txt`.

Microsoft drops offers that aren't refreshed within 30 days, and the feed price must match the price on the product page. Keep the nightly task enabled.

## Fields

See the field table on the [Google page](google.md#fields). The brand, GTIN, gender and other custom fields work the same way; see [Product identifiers and custom fields](custom-fields.md). The Data Builder version stores rows in a field coded `microsoft_merchant_data`.
