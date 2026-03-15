---
name: wine-menu-processing
description: Use this skill when asked to extract wine items from `menu.json` and generate a wine HTML page modeled after `bourbon_new.html`.
---

Use this skill when the task involves building a wine export and HTML page from menu data.

Expected files:

- `menu.json`
- `bourbon_new.html` (used as the CSS/layout template)

Expected output:

- `wine.html`

Follow this process:

1. Extract wine items from `menu.json`.
   - Find the `Wine` menu group inside the `Alcohol Drink Selections` menu.
   - Collect items from the `White Wine` subgroup and the `Red Wine` subgroup.
   - Also collect any items sitting directly on the `Wine` group (not in a subgroup) — these are typically featured bottles and should be placed in the `Red Wine` section.
   - Ignore subgroups with 0 items (`Special Red Wines`, `Special White Wines`, `By the Glass`).

2. Resolve pricing for each item.
   - Each wine item has a flat `price` field (no size-specific modifier groups).
   - Items whose name starts with `BTL` are bottle sales — format price as `Bottle $X.XX`.
   - Items whose name starts with `GLS` are glass sales — format price as `Glass $X.XX`.
   - Skip any item where `price` is 0 or missing.

3. Clean item display names.
   - Strip the leading `BTL ` or `GLS ` prefix from every item name before displaying it.

4. Write short tasting note descriptions.
   - For items that have a description in `menu.json`, extract the flavor notes only:
     - Strip all emoji characters.
     - Remove multi-line blog-style text (distillery history, headers, bullet points).
     - Keep only a single line in the format: `Region · key flavor notes` or just `key flavor notes`.
     - Cap descriptions at ~75 characters.
   - For items with empty or placeholder descriptions, write a concise original description based on the wine's varietal, region, and typical flavor profile.
   - Never include emoji in descriptions.

5. Sort items.
   - Sort wines alphabetically by display name within each section.

6. Build `wine.html`.
   - Copy the full `<head>` block and CSS from `bourbon_new.html` exactly — do not alter the styles.
   - Change `<title>` to `Wine Menu`.
   - Render two section headers: `White Wine` then `Red Wine`.
   - For each item render:
     ```html
     <tr class="section-header"><td colspan="2">{Section Name}</td></tr>
     <tr>
       <td>
         <div class="name">{Display Name}</div>
         <div class="desc">{Description}</div>
         <div class="sizes">{Bottle $X.XX or Glass $X.XX}</div>
       </td>
     </tr>
     ```
   - Omit the `<div class="desc">` row entirely if an item has no description.

Implementation guidance:

- Match the visual style of `bourbon_new.html` precisely — same table layout, same CSS classes.
- Do not include emojis anywhere in the output HTML.
- Keep descriptions short and useful — flavor notes only, no marketing prose.
- If a wine appears both as a BTL and GLS item (same base name), list them as two separate rows so both price points are visible.
- Keep JSON/HTML output deterministic so repeated runs produce the same result.
