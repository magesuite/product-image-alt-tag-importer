# MageSuite_ProductImageAltTagImporter

## Overview

- Module: `MageSuite_ProductImageAltTagImporter`
- Namespace: `MageSuite\ProductImageAltTagImporter`
- Package: `creativestyle/magesuite-product-image-alt-tag-importer`
- GitLab repo: `magesuite/product-image-alt-tag-importer`
- Project: reusable MageSuite module, built for the Rieker project (RK)
- Depends on:
  - `Magento_ImportExport`: import entity, behaviour model, sample file provider
  - `Magento_Catalog`, `Magento_Store`: media gallery tables and store repository (not declared in `module.xml` sequence)

## Summary

Adds the "Product Image Alt Import" entity (`product_image_alt`) to System > Data Transfer > Import, so shop owners can set product image labels (alt texts) in bulk from a CSV with the columns `filename`, `label` and `store_view_code`. Rows are matched to media gallery entries by the stored image path and written per store view into `catalog_product_entity_media_gallery_value.label`, with a downloadable sample file.

## Features

### 1. Image alt import entity (RK-291, RK-1937)

- Why: shop owner wants to update image alt tags in bulk instead of per product; later extended to import alts per store (French store)
- Entry: `etc/import.xml`, entity `product_image_alt`, model `Model/Import/AltTag.php`, behaviour `Magento\ImportExport\Model\Source\Import\Behavior\Basic`
- DB: `catalog_product_entity_media_gallery_value.label`, rows joined with `catalog_product_entity_media_gallery` (`Model/MediaGallery.php`)
- Logic:
  - all three columns are required per row; `filename` must equal the stored gallery `value` (e.g. `/m/a/image.jpg`), since the select uses `value IN (...)`
  - per bunch, all gallery values for the bunch's filenames are loaded in one select
  - an existing row for the target store is updated (matched by `record_id`); otherwise the store `0` row is copied with the new store ID and inserted (keeps `position`, `disabled`)
  - unknown filename or unknown store code is reported as `ImageNotFound`
- Gotchas:
  - only the first matching gallery entry is updated: an image path shared by several products changes one product only
  - two rows for the same file and store in one bunch, both falling back to store `0`, insert two rows (`record_id` null); RK-2178 fixed duplicates only for rows that already have a store row
  - writes with `insertOnDuplicate()` keyed on `record_id`, which the coding standards forbid
  - hardcodes `entity_id` from the value table; on Adobe Commerce that table links by `row_id`, so the import fails there
  - no cache clean or reindex after import: FPC and product caches keep the old labels until cleaned
  - the `behavior` choice in the admin is ignored: every import is an add/update

### 2. Sample file (RK-2250)

- Entry: `etc/di.xml` (global), item `product_image_alt` in `Magento\ImportExport\Model\Import\SampleFileProvider` `samples`; file `Files/Sample/product_image_alt.csv`
- Gotchas:
  - the file name must equal the entity code, or "Download Sample File" returns 404

## Tests

- `Test/Integration/Model/Import/AltTagTest.php`: imports `Test/Integration/_files/import.csv` and checks the label for the default and a second store view
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-product-image-alt-tag-importer/Test/` (run as in `mgs-cli`)
- Not covered: validation errors, unknown images, duplicate rows, files shared by several products
