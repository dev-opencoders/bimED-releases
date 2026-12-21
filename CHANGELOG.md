# bimED changelog

## 0.1.0

Initial bimED release for Revit 2025, 2026, and 2027.

### Revit add-in

- Added the bimED ribbon tab with a ScheduleSync panel for Excel export and import and a Help panel with About bimED.
- Added bimED icons to the ribbon and window title bars. About displays Version 0.1.0, with the build identifier available on hover.

### Export to Excel

- Added a two-pane Export window with schedule search and filters, a field preview with access and reasons, and counts for the selected schedules and fields. Preview rows use the same access colors as the Excel cells.
- Added export scope for the entire model or elements visible in the active view. For schedules with **Itemize every instance** turned off, choose one row per element or retain the Revit schedule grouping.
- Added read-only Element ID and optional IFC GUID columns to element-based worksheets. Type parameters are read-only by default and can be made editable in Export Options. Cells for missing parameters use a dotted grey fill.
- Added one row per key for key schedules and key selection lists for fields such as Room Style. Material takeoffs export as read-only worksheets with Revit's displayed grouping and totals.

### Import from Excel

- Added Element ID to the import preview alongside the worksheet, Excel row, field, and current and new values. **Show in Model** locates the selected elements.
- Conflict notes show the exported value and the current Revit value. Conflicts start unselected and require selection before applying the Excel value.
- Material takeoff worksheets are skipped during import. Selected edits to supported fields are applied in a single Revit undo step.
