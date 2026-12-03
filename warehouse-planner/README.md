# Warehouse planner (3D)

One self-contained HTML file (`index.html`) for planning the 77.92 × 39.66 m warehouse.
Open it in any desktop browser; it works offline because three.js r147 (MIT) and the IBM Plex Sans Arabic font (SIL OFL) are embedded in the file.

- Add racks, shelving, pallets, boxes, containers, cabins, tanks, partitions, floor zones, a forklift or a custom box by exact length, width and height (metres or centimetres).
- Forklift aisles are items too: add, move, resize, rotate or delete them. Plans saved before this change get the two original aisles (D3 3.90 m and the 1 m middle aisle) added back.
- Ready-made plan (Save tab), taken from the earlier AutoCAD planning session: the solar stock (217 stacks / 427 pallets) in Section 2, the American line pieces marked as present in the Excel (15 items, 41 pieces, named with their Excel number) in Section 4 on both sides of a 3.50 m forklift aisle, the 8 racks (3.50 x 1.30 m) along the D3 aisle, and the D3 loading area at 6 x 6 m. New visitors open it by default.
- Group edits: select all items of a kind and give them one size; Excel (CSV) export of every item with its number, size, corner position and section.
- Custom objects, cartons and tanks can sit on a pallet (1.20 x 1.00, 1.20 x 0.80, 1.10 x 1.10 or sized to the object), or be placed on the nearest empty pallet in the plan.
- Position is the item's corner: X from the D1 end wall, Y from the doors wall. Leave X/Y empty to drop it into the nearest free spot.
- Repeat rows (along length, along width, stacked) with a set gap.
- Warnings for overlaps with columns, the forklift, other items, and for items on aisles or outside the walls. Free distance to the nearest wall or object on all four sides.
- 3D and plan (top) views, a measuring tool, undo/redo, keyboard nudging (arrows, Shift, R, Delete).
- Multi-select (Shift/Ctrl+click, box select with the mouse, or the multi-select button on touch): move, rotate, align, distribute, duplicate, drop, lock or delete a group together. Ctrl+A selects all.
- Export: AutoCAD DXF (R12, layers per item type, millimetres or metres, locked title block), 2D plan as PDF (A3) or PNG with an item schedule, and a screenshot of the current view.
- Every export carries the credit: Abdulaziz Alsahbi, employee no. 1200, Desert Technologies Industries.
- The draft saves in the browser automatically; export/import JSON to move a plan between devices or between this file and the online page.

The warehouse geometry comes from the earlier "Warehouse 3D Model" scene data, with the solar-panel stock in Section 2 removed, and is embedded in the page.
