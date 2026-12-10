# Install the module

MivaLabs Feed Builder is one compiled file:

| File in this repository | Source |
|---|---|
| `mivalabsfeedbuilder_1.0.3.mvc` | `mivalabsfeedbuilder_1.0.3.mv` |

## Install

1. In the admin, go to **Settings > Domain Settings > Modules**.
2. Click **Add Module** and upload `mivalabsfeedbuilder_1.0.3.mvc`.
3. Go to **Settings > Modules**, search for MivaLabs Feed Builder and click **Install**.

The module does nothing in a store until it's installed there: uploading it to the domain creates no tables, settings or tasks. After installing:

- **Marketing > Feeds > Add Feed** lists **MivaLabs Feed Builder** as a feed type. That's the Feed Builder.
- **Settings > Utilities** has a **MivaLabs Data Builder** tab, which lists the Data Builder fields and is where you add them (see [Set up a field](../data-builder/setup.md)).
- A scheduled task named "Regenerate Queued Feed Builder Feeds" is added. It is disabled and has no trigger. See [Running and delivering feeds](../feed-builder/running.md) for when to turn it on.
- Data Builder fields need their own tasks (operation "Recompute Data Builder Field"). See [Scheduled tasks](../data-builder/scheduled-tasks.md).

Miva lists every feed module uploaded to the domain under Add Feed, installed or not, and a module can't hide itself from that list. If the module isn't installed in the store, choosing it shows "MivaLabs Feed Builder is not installed in this store" and the feed can't be saved. Its scheduled tasks show the same message. Provisioning imports don't install the module either; install it before importing.

## Update

1. Go to **Settings > Domain Settings > Modules** and open MivaLabs Feed Builder.
2. Upload the new `.mvc` with the module's update option and click **Update**.

Copying the file onto the server isn't enough: Miva reads the module's feature list and version when the file is uploaded. Miva then runs the module's update step in every store where it's installed. Feeds, Data Builder fields, stored values and scheduled tasks are kept.

| Version | Changes | Store changes on update |
|---|---|---|
| 1.0.3 | Fixes orders failing with "MvDO: Unable to find function 'Module_Notify_Product_OutOfStock'". Miva calls this function, and `Module_Notify_Product_LowStock`, on the module when an order takes a product to its out-of-stock or low-stock level; 1.0.2 and earlier didn't have them, so placing or creating that order stopped with an error. | None. Update the module to fix orders. |
| 1.0.2 | Fixes for variant feeds and channel validation. Conditions are checked against each variant row, so a product priced at 0 with its prices on its options no longer loses its variants to "Price greater than 0". Image URLs are percent-encoded (`Blue Scarf.jpg` becomes `Blue%20Scarf.jpg`). Strip HTML also removes HTML comments and decodes entities such as `&nbsp;` and `&amp;`. A variant part used by more than one product gets a unique code under every product but the first; see [Parts shared by several products](../feed-builder/variants.md#parts-shared-by-several-products). | None. Feeds pick up the changes on their next build. Item ids of shared parts change under the products that don't own them. |
| 1.0.1 | Adds the (Variant Options) source, for the `variant_dict` column of the ChatGPT feed. The ChatGPT channel files map it. | None. Existing feeds aren't changed; see [Feeds imported before 1.0.1](../channels/chatgpt.md#feeds-imported-before-101). |
| 1.0.0 | First release | |

## What the install creates

The Feed Builder part creates two tables. The table prefix is the store's, for example `s01_`.

| Table | Holds |
|---|---|
| `FeedBuilderRegistry` | One row per Feed Builder feed: its code, trigger, page code, source and whether it uses category paths |
| `FeedBuilderQueue` | Feeds waiting to be rebuilt after a product change |

The Data Builder part creates three tables.

| Table | Holds |
|---|---|
| `FeedDataFieldRegistry` | One row per Data Builder field: its source, trigger, page code, format, field map and variant setting |
| `FeedData` | The stored value for each record. The value column is a text column, so long rows are never cut. |
| `FeedDataQueue` | Records waiting to be recomputed, with a priority |

Each feed or field also gets an admin page, coded `FEEDBUILDER_<feed code>` or `FEEDDATAFIELD_<field code>`. That page holds its settings. **Edit Feed Builder** (on the feed) and the field's row on the MivaLabs Data Builder tab open it.

## Uninstall

Remove the module in two steps: uninstall it from each store, then delete it from the domain.

### 1. Uninstall from the store

1. Delete the MivaLabs Feed Builder feeds under **Marketing > Feeds**. Data Builder fields don't need deleting first.
2. Delete the module's scheduled tasks under **Settings > Store Settings > Scheduled Tasks**: the feeds' tasks and the Data Builder fields' Recompute Data Builder Field tasks. "Regenerate Queued Feed Builder Feeds" can stay; uninstalling removes it.
3. Go to **Settings > Modules** and uninstall MivaLabs Feed Builder.

Miva refuses to uninstall a module while a feed or scheduled task uses it. The message names which: "is in use by one or more feeds" or "is in use by one or more scheduled tasks".

Uninstalling deletes everything the module created in the store: every feed's builder page, every Data Builder field with its page and stored values, the shared settings items, all five tables and the module's scheduled tasks.

Export anything you want to keep first. A skin export includes every Feed Builder feed's settings; see [Running and delivering feeds](../feed-builder/running.md#skin-export).

### 2. Delete from the domain

Once the module is uninstalled from every store, delete it under **Settings > Domain Settings > Modules**. While any store still has it installed, Miva reports "is in use by one or more stores, and cannot be deleted".

!!! warning "Removing a module with SQL"
    If a module is removed by deleting rows in the database instead of uninstalling it, its tables stay behind. Installing it again then fails with errors such as `Table s01_FeedBuilderRegistry already exists`. Uninstall from **Settings > Modules** instead.
