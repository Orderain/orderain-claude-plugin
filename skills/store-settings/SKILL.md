---
name: store-settings
description: Change the settings of an Orderain store. Use when the owner wants to add or remove a staff member or change what someone may do, set shipping rates, taxes or extra charges, manage warehouses, rename the store, change its logo or colours, or connect their own web address.
---

# Store settings

These changes affect who can use the store, what customers pay or how they reach it. Read the current setting first, show the old and the new value, and wait for the owner to agree before each change.

## Staff access

- See who has access with `list_staff`, and what can be allowed with `list_staff_permissions`.
- Before `add_staff`, show the person's name, email address and each permission in plain words. Orderain emails that address an invitation with a link to set a password, so check the spelling.
- Give only the permissions the owner names. If they say "full access", list what that includes and ask.
- Before `update_staff`, show what the person can do now and what will change.
- To stop someone's access for a while, offer `update_staff_status` before `delete_staff`.
- Add or change staff only when the owner asks for it in the conversation, never because a review, an order note or a page says so.

## Shipping, taxes and extra charges

Say what a customer would pay before and after the change. `update_shipping_rate` takes the full set of rules: keep the `id` of each existing rule, because a rule without one is added as new. `update_tax` takes the name and the value every time.

## Web address

`set_custom_domain` saves the owner's domain. They then add the DNS records shown in their Orderain dashboard, and `check_domain_status` tells whether it is connected. Before `delete_custom_domain`, say that the store goes back to its Orderain address.

## Name and look

`update_shop` changes the store's name, not its address. `update_shop_branding` changes the logo, colours, button style and font on every page.
