---
name: financial-model-retriever
description: Retrieve financial models (DCF, LBO, Comps, Sensitivity Analysis, etc.) from the Finmodel Obsidian vault. Use this skill whenever the user asks about a financial model, valuation methodology, or wants to see model templates/structures. Triggers on terms like "DCF", "discounted cash flow", "LBO", "leveraged buyout", "comps", "comparable analysis", "sensitivity", "financial model", "valuation model", or any reference to financial modeling frameworks stored in Obsidian.
---

# Financial Model Retriever

Retrieves financial model content from the **Finmodel** Obsidian vault using the `obsidian` CLI.

## File organization

This skill assumes the following conventions:
- **Filenames**: Match the model name (e.g., `DCF Model.md`, `LBO Model.md`)
- **Tags**: All lowercase model name (e.g., `#dcf`, `#lbo`, `#comps`)

## Workflow

1. **Identify the model type** from the user's request

2. **Search for the model** using both name and tag patterns:
   ```bash
   obsidian vault="Finmodel" search query="dcf OR #dcf" limit=10
   ```

3. **Read the matching file(s)**:
   ```bash
   obsidian vault="Finmodel" read file="<note-name>" silent
   ```

4. **Return the content** to the user

## Search patterns

| User asks about | Search query |
|-----------------|--------------|
| DCF / Discounted Cash Flow | `DCF model OR dcf model OR dcf OR #dcf OR #dcfmodel` |
| LBO / Leveraged Buyout | `LBO model OR lbo model OR lbo OR #lbo OR #lbomodel` |
| Comps / Comparable Companies | `Comps OR comps OR comparable OR #comps` |
| Sensitivity Analysis | `Sensitivity analysis OR sensitivity analysis OR sensitivity OR #sensitivity OR #analysis` |
| Precedent Transactions | `Precedent transactions OR precedent transactions OR precedent OR #precedent` |
| Other models | `<Model name> OR <model name> OR <shortname> OR #<shortname> OR #<shortnamemodel>` |

## Example usage
filename is always in front of tags in query param. and more specific filename or tags come first 
**User:** "Show me the DCF model"
the financial information is "DCF model", so the query param should be "DCF model", "dcf model", "#dcf" and "#dcfmodel"
```bash
obsidian vault="Finmodel" search query="DCF model OR dcf model OR dcf OR #dcf OR #dcfmodel " limit=3
```
Then read the most relevant result:
```bash
obsidian vault="Finmodel" read file="DCF Model" silent
```

**User:** "I need the sensitivity analysis template"
the financial information is "sensitivity analysis template", so the query param should be "sensitivity analysis template", "sensitivity analysis", "sensitivity", "#sensitivity", "#analysis"
```bash
obsidian vault="Finmodel" search query="sensitivity analysis template OR sensitivity analysis OR sensitivity OR #sensitivity OR #analysis" limit=3
```
Then read the most relevant result:
```
obsidian vault="Finmodel" read file="<matching-file>" silent
```

## Notes

- Use `silent` flag to prevent files from opening in Obsidian
- The search query uses `OR` to match both filenames and tags
- If multiple results match, read the most relevant or list options
- Always include `vault="Finmodel"` to target the correct vault
- Tags can be anywhere in the file - inline or in frontmatter
