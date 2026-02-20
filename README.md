# CFLOW Document Organization

This workspace contains organized CFLOW workflow assets split by priority and BRD version.

## Main Folders

- `CFLOW_HIGH/` - high-priority workflows
- `CFLOW_LOW/` - low-priority workflows
- `CFLOW_REMAINING_IMAGES/` - categorized workflow/image assets that are outside current HIGH/LOW mapping

## Naming Convention (Cross-Platform Safe)

To avoid clone/sync issues across different operating systems (especially Windows), paths were normalized to:

- ASCII-only names
- underscores (`_`) instead of spaces
- no trailing spaces
- no Unicode dash/special punctuation

Examples:

- `CFLOW_HIGH/2_Travel_Authorization_and_Hotel_Accommodation`
- `CFLOW_LOW/3_Food_Service_Complimentary_Request_Slip`
- `CFLOW_LOW/1_Finished_Product_Evaluation`

## Rename History

Old-to-new path changes are tracked in:

- `RENAME_MAP.tsv`

Use this file when scripts/bookmarks still reference old folder names.

## Organization References

- `CFLOW_ORGANIZATION_TABLE.md` - workflow-level organization mapping
- `CFLOW_REMAINING_IMAGES/BRD1_UNMAPPED_CATEGORIZED/CATEGORIZATION_INDEX.md` - BRD1 outside categorization
- `CFLOW_REMAINING_IMAGES/BRD2_UNMAPPED_CATEGORIZED/CATEGORIZATION_INDEX.md` - BRD2 outside categorization

## Empty Top-Level Items Check

Rechecked with your rule: images + BRDs + any file all count.  
Only these top-level items are truly empty (no files inside at all):

### CFLOW_HIGH

- `1_IT_Report_Request`
- `2_CAPEX_Budgeted`
- `2_Material_Evaluation_Request_(MER)`
- `2_RPT_Tax`
- `2_Supplier_and_Employee_BP_Request`

### CFLOW_LOW

- `1_Security_Bank_Liquidation_(SBL)_Sales`
- `3_Weekly_Expense_Report_(WER)_Domestic_Sales`
