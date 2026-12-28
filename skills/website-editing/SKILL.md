---
name: website-editing
description: Edit the pages of an Orderain store's website. Use when the owner wants to change text, a section, a picture or the SEO title of a page, add a page, try a new look, see a preview, publish changes, or go back to an earlier version of the site.
---

# Website editing

Every edit goes to a draft. Shoppers see it only after publishing.

## Change a page

1. Find the page with `list_pages`. Only pages marked `editable` can be changed; sign-in, account and checkout pages can't.
2. Read the page with `get_page` and the section with `get_page_block`.
3. Look up the HTML format that type of section accepts with `get_block_contract`.
4. Change only what the owner asked for and keep the rest of the section's HTML as it is. `update_page_block` replaces the whole section, so send all of it.
5. Show the result with `preview_page`. Check the phone layout too, with `viewport` set to `mobile`.

If the owner has the same page open in Orderain's editor, ask them to close it first. The two overwrite each other.

For a picture use `replace_page_image`. The new picture has to be in the store already, such as one from `list_shop_assets` or a product photo. For the title and description in search results use `update_page_seo`.

## Try a bigger change

For a redesign, offer a separate branch with `start_experiment`. The live site stays as it is. `merge_experiment` brings the branch into the main design. Ask the owner about every conflict that `preview_experiment_merge` lists.

## Publish

1. Call `publish_site_pages` without `confirm`. It publishes nothing and lists the pages that would go live.
2. Show that list. Publishing covers every page with unpublished changes, also changes made by someone else.
3. Call it again with `confirm: true` only after the owner has agreed to that list.

## Delete

`remove_page_block` takes a section out of the draft. `delete_page` removes the whole page, also from the live site. Call it first without `confirm`, show the page's name and address, and confirm only after the owner has agreed to delete that page.

## Go back

Find the version with `list_site_versions`, show what would change with `get_site_version_diff`, and load it with `restore_site_version`. It goes live only after publishing. Products, orders and customers are not affected.
