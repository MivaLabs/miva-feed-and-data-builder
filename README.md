# MivaLabs Feed Builder

A Miva Merchant module (`mivalabsfeedbuilder`) for building product and category feeds for Google Merchant Center, Microsoft Merchant Center, Meta, Pinterest, ChatGPT and other channels.

- Feed Builder is a feed type with a point-and-click builder: choose the products, map fields to columns, and preview the output as CSV (comma, tab or pipe), JSON or XML.
- Data Builder, on the MivaLabs Data Builder tab under Settings > Utilities, stores each product's and variant's finished feed row and recomputes only the products that change, so feeds for large catalogs build in seconds.

## Install

1. In the admin, go to **Settings > Domain Settings > Modules**, click **Add Module** and upload `mivalabsfeedbuilder_1.0.2.mvc`.
2. Go to **Settings > Modules**, search for MivaLabs Feed Builder and click **Install**.

See [Install the module](docs/getting-started/install.md) for what the install creates and how to uninstall.

## Documentation

The full documentation is in [`docs/`](docs/index.md), written for [ProperDocs](https://properdocs.org/). To view it as a site, run these in this folder:

```text
pip install properdocs properdocs-theme-mkdocs
properdocs serve
```

Then open http://127.0.0.1:8000. `properdocs build` writes a static site to `site/`.

## Repository layout

| Path | Contents |
|---|---|
| `mivalabsfeedbuilder_1.0.2.mv` | Module source |
| `mivalabsfeedbuilder_1.0.2.mvc` | Compiled module, ready to upload |
| `provisioning/` | Ready-made channel feed files. See [Ready-made channel files](docs/channels/index.md). |
| `docs/`, `properdocs.yml` | Documentation |
