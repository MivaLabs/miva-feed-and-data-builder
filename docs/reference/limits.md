# Limits

| Item | Limit | Module |
|---|---|---|
| Products read per batch | 500 | Both |
| Time per Data Builder task run | 240 seconds, or less if the request would time out first (60-second margin) | Data Builder |
| Additional Images per row | 10 | Both |
| Image types per Additional Images field | 10 | Both |
| Category Path depth | 20 levels | Both |
| Feed or field code used in the page code | 50 characters including the `FEEDBUILDER_` or `FEEDDATAFIELD_` prefix | Both |
| Preview rows | 10 | Feed Builder |
| Records read by the Preview tab | 5,000 | Feed Builder |
| Preview records | 5 records, 3 variants each | Data Builder |
| Stored value length | No limit (text column) | Data Builder |

Feed Builder sets no time limit of its own. A feed run is limited by the server's request time limit; scheduled tasks usually get longer than a page request. On a test store with 14,499 products and 42,478 variants, a Google feed with variants built directly took about 142 seconds. If a feed gets close to the limit, use Data Builder. See [Which module to use](../getting-started/choosing.md).

Data Builder's refresh needs MySQL/MariaDB or PostgreSQL. On other databases the All Records refresh reports "Unsupported DBAPI".
