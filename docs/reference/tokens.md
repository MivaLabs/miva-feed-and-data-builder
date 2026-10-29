# Header and footer tokens

Feed Builder replaces these tokens in a feed's Header and Footer text when the feed is built.

| Token | Becomes |
|---|---|
| `{{domain}}` | The store's protocol and host, for example `https://www.example.com` |
| `{{store_url}}` | The storefront URL: the canonical storefront link from URL Management, or `merchant.mvc?Screen=SFNT&Store_Code=...` |
| `{{store_name}}` | The store name |
| `{{store_email}}` | The store email address |
| `{{date}}` | The build date and time in ISO 8601 |
| `{{tab}}` | A tab character |
| `{{newline}}` | A line break, using the feed's Line Ending setting |

Tokens are plain text replacements; there's no other template syntax. In XML feeds the domain, URL, name and email are entity-encoded.

Data Builder's settings page has the same Header and Footer tabs and tokens, but Data Builder doesn't write that text. Put it on the Feed Builder feed.

See [Header and Footer tabs](../feed-builder/header-footer.md) for examples.
