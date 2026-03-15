---
name: bourbon-menu-processing
description: Use this skill when asked to extract bourbon and rye items from `menu.json`, remove in-stock inventory items from the result using `inventory.json`, and generate an updated bourbon HTML page from `bourbon.html`.
---

Use this skill when the task involves building a bourbon-focused export and HTML page from menu and inventory data.

Expected files:

- `menu.json`
- `inventory.json`
- `bourbon.html`

Expected outputs:

- `bourbon.json`
- `bourbon_new.html`

Follow this process:

1. Build `bourbon.json` from `menu.json`.
   - Find all menu items in the `Reserve Bourbon/Rye` and `Bourbon/Rye` sections.
   - Preserve those two section groupings in the output.
   - For each item, look up its `sizeSpecificPricingGuid`.
   - From that pricing entry, look up each `modifierOptionReferences` entry.
   - Resolve each referenced modifier option to its `name` and `price`.
   - Sort the resolved modifier options alphabetically by `name`, then by `price`.
   - Concatenate the resolved modifier names and prices into a common list for the item.

2. Remove inventory matches.
   - Compare the bourbon items against `inventory.json`.
   - Remove any item from `bourbon.json` if it already appears in `inventory.json`.

3. Create `bourbon_new.html` from `bourbon.html`.
   - Use `bourbon.html` as the template or starting point.
   - Populate it with the filtered bourbon data.
   - Add any missing descriptions that are available from the source data.

4. Order items within each section.
   - Sort bourbons alphabetically inside each section.
   - Keep `Well Bourbon` at the top of its current section instead of sorting it with the rest.

5. Shorten descriptions.
   - Get descriptions for each bourbon item that doesnt have one. Search internet for the item name and find a concise description.
   - Rewrite each bourbon description to a single sentence.
   - Keep the shortened description clear and useful.


Implementation guidance:

- Match source section names exactly when possible.
- Preserve existing data whenever practical instead of inventing values.
- If multiple source locations can provide a description, prefer the most specific bourbon item description.
- Keep JSON output structured and deterministic so repeated runs produce the same result.
- When generating HTML, preserve the existing page structure and styling patterns from `bourbon.html`.
