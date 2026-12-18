# Repository custom instructions

When a task involves mapping coffee Product IDs to catalog Models, load and follow `.github/skills/coffee-mapping-model/SKILL.md`.

In particular:

- Use `references/CF.xlsx` and its `Model` column as the only allowed Model vocabulary.
- Base mappings on `Product ID` and `Product Item Name`, plus official or reputable product listings when needed.
- Apply the Mixed rules for combinations of flavors or product lines.
- Return exactly two columns: `Product ID` and `Model`.
- Never return `Product Item Name` or invent a Model outside the reference library.
