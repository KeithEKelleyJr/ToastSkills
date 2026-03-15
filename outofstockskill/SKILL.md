---
name: outofstockskill
description: Use this skill when asked to cross-reference `inventory.json` with `menu.json` and list all tracked inventory items grouped by their menu group, showing each item's name, price, and stock status. Output goes to `out list.text`.
---

Use this skill when the task involves generating an inventory × menu cross-reference report.

Expected files:

- `menu.json`
- `inventory.json`

Expected output:

- `out list.text`

Follow this process:

1. Load both files.
   - Parse `inventory.json` as an array of inventory records, each with `guid`, `status` (`OUT_OF_STOCK` or `QUANTITY`), and `quantity`.
   - Parse `menu.json` and walk the full menu tree: `menus → menuGroups → menuItems`.

2. Match items.
   - Match each inventory record to a menu item by comparing `inventory.guid` to `menuItem.guid`.
   - Only include items that appear in **both** files.

3. Group results.
   - Group matched items by their parent menu name and group name.
   - Sort groups alphabetically by menu name, then group name.

4. Format `out list.text`.
   - Write a header: `INVENTORY × MENU CROSS-REFERENCE` and `Grouped by Menu & Group`.
   - For each group write:
     ```
     Menu: {Menu Name}
     Group: {Group Name}
     -------------------------------------------------------
       {Item Name}  ${price}  [OUT_OF_STOCK]
       {Item Name}  ${price}  [QUANTITY  (qty: {n})]
     ```
   - For `QUANTITY` items, include the quantity count in parentheses.
   - For `OUT_OF_STOCK` items, omit the qty field.
   - At the end write a footer: `Total: {n} items across {n} groups`.

5. Write the output to `out list.text` in the current working directory.

Implementation guidance:

- Match **only** by `guid` — do not fall back to name matching.
- An item may appear in multiple menu groups (e.g., Miller Lite in both Happy Hour and Jack's After Dark) — list it once per group.
- Do not filter by status — include both `OUT_OF_STOCK` and `QUANTITY` items.
- Keep output deterministic so repeated runs produce the same result.
- Print the full report to stdout as well as writing to the file.
