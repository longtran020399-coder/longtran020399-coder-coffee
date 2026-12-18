---
name: coffee-mapping-model
description: Map coffee Product IDs to the exact catalog Model using Product Item Name, verified product listings, and references/CF.xlsx.
---

# Coffee Product Model Mapping

Map each coffee Product ID to a Model in the repository's `references/CF.xlsx` workbook. Use the `Model` column as the only allowed output vocabulary. Never invent, paraphrase, or return a Model that is not present in that column.

## Inputs and research

- Read the supplied product data and use `Product ID` and `Product Item Name` to identify each item. Process only products in the Coffee category.
- Inspect `references/CF.xlsx`, including its `Model` column, before assigning any Model. Preserve the exact spelling, capitalization, punctuation, and Vietnamese diacritics from the matching library entry.
- Research the exact listing using the brand's official website first, then reputable e-commerce listings when needed. Check the listing's variants and bundle contents, not just its title. Use manufacturer information only to resolve product identity; the output brand is the consumer-facing Brand, not a different Manufacturer.
- Do not infer a flavor, product line, or bundle composition from packaging size, promotional wording, or an ambiguous title. If the listing or reference workbook is unavailable, or evidence is insufficient to identify an exact library Model, stop and request the missing input or clarification rather than guessing.

## Model selection

Use the Brand + Product Line + Model naming structure, selecting the closest exact Model already in the library. Include the distinctive product line or flavor for a single product (for example, `Nescafé 3in1 Đậm Đà Hài Hòa`, `Trung Nguyên Sáng Tạo 1`, or `G7 3in1`), but omit manufacturer names.

Apply these rules to all products and selectable variants in a Product ID:

1. One product/model only: return that model, even if the listing sells multiple packs, weights, or quantities of it.
2. Multiple products or selectable options from the same product line: use that Brand + Product Line + `Mixed` model from the library. This applies even when the options are different flavors or numbered models in that line.
3. Multiple product lines from the same brand: use that Brand + `Mixed` model from the library.
4. If the listing mixes coffee products from different brands, use a library `Mixed` Model only if the library provides an applicable exact entry; otherwise request clarification. Do not invent a cross-brand label.
5. A multi-pack of the same flavor/model is not Mixed. Packaging size, quantity, gifts, and promotional text do not change the Model.

Examples of the intended distinctions:

- Nescafé 3in1 flavor variants → `Nescafé 3in1 Mixed`
- Trung Nguyên Sáng Tạo numbered variants → `Trung Nguyên Sáng Tạo Mixed`
- Nescafé 3in1 together with Nescafé Café Việt → `Nescafé Mixed`
- Two packs of the same Nescafé 3in1 flavor → the single-flavor Model, not Mixed

The examples illustrate the rules only; use a value only when that exact Model exists in `references/CF.xlsx`.

## Output

Return a table with exactly two columns, in this order: `Product ID` and `Model`. Include one row per input Product ID. Never include or reproduce `Product Item Name` in the output. Remove advertising claims, gifts, packaging terms, dosage/form wording, weights, and quantities from the Model. Do not add explanations or extra columns to a successfully completed result.
