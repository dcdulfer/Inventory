# Barraco's Daily Kitchen Purchasing — Regression Test Plan

**Version:** 1.0  
**Target Files:** `index.html`, `manifest.json`, `sw.js`  
**Purpose:** Repeatable end-to-end verification suite to ensure new enhancements do not break existing inventory counting, supplier SMS ordering, master catalog management, import/export, or offline PWA persistence.

---

## 1. Pre-Test Setup
1. Open the app in a desktop browser (Chrome/Edge/Safari) and a mobile viewport (`390x844` iPhone / Android emulation).
2. Open DevTools Console and verify **zero** uncaught JavaScript errors or failed local asset requests on initial load.
3. Clear `localStorage` (`localStorage.removeItem('barracos_purchasing_pwa_v1')`) and reload to confirm clean initialization with the **60 default items**, **7 stocking locations**, and **6 suppliers**.

---

## 2. Functional Test Matrix

### Suite A: Daily Count & Shelf Ordering
| ID | Test Case | Steps | Expected Result |
| :--- | :--- | :--- | :--- |
| **TC-A01** | Location Switching | Tap each of the 7 stocking locations in the left rail / top pill bar. | Active location highlights in red; item list updates to show only items in that location; item count pill matches visible items. |
| **TC-A02** | Quantity Stepper (`+` / `–`) | Tap `+` twice on an item, then tap `–` once. | Quantity increments `0 → 1 → 2 → 1`; card highlights with green border; location pill shows flagged item count; top `Orders` badge updates. |
| **TC-A03** | Direct Decimal & Invalid Input | Tap the numeric input box, type `2.5`, and blur/press Enter. Next, type `-4` or `abc` and blur. | `2.5` is accepted and formatted cleanly; `-4` or `abc` resets to `0` without NaN errors. |
| **TC-A04** | Scoped & Global Search | Type `mozzarella` in Daily Count search. Then type `all:mozzarella`. Tap `✕` clear button. | Scoped search filters current location only; `all:` searches across all 7 locations and shows location badges; `✕` restores full list. |
| **TC-A05** | Flagged Only Filter | Flag 2 items across 2 different locations, then toggle **Flagged Only**. | Only items with `qty > 0` in the selected location appear; toggling off restores all items. |
| **TC-A06** | Shelf Reordering (Buttons & Drag) | In an unfiltered location, click `▼` on item #1, or drag the 6-dot handle of item #3 to position #1. Reload page. | Item moves to new position, toast confirms `"Updated shelf order"`, and order persists in `localStorage` after reload. |

### Suite B: Supplier Orders & Clipboard SMS Formatting
| ID | Test Case | Steps | Expected Result |
| :--- | :--- | :--- | :--- |
| **TC-B01** | Supplier Auto-Grouping | Flag items belonging to two different suppliers (e.g., `Greco & Sons` and `Sysco Chicago`). Switch to **Orders** tab. | Top badge shows `2`; left pane lists both suppliers with accurate item counts; right pane shows itemized breakdown and plain-text SMS preview. |
| **TC-B02** | SMS Output with Unit vs. Blank Unit | Flag 1 item with unit `Case (48 lb)` (`qty: 2`) and 1 item with a blank unit (`qty: 3`). Check SMS preview. | Line 1 formats as `2 Case (48 lb) - <Name>`; Line 2 formats as `3 - <Name>` (no double spaces). |
| **TC-B03** | One-Tap Copy & Status Tracking | Tap **Copy Order to Clipboard**. | Clipboard receives exact plain text; supplier status changes to `✓ Copied / Done`; toast confirms copy. |
| **TC-B04** | Order Invalidation on Qty Edit | Return to **Daily Count** and change the quantity of an item for a `✓ Copied / Done` supplier. Return to **Orders**. | Supplier badge automatically changes from `✓ Copied / Done` to `Updated • Re-copy`. |
| **TC-B05** | Start New Daily Count | Tap **Start New Count** in header and confirm modal. | All item quantities reset to `0`, all supplier completion badges clear, and `Orders` badge resets to `0`. |

### Suite C: Manage Master Items (CRUD & Defect Regression)
| ID | Test Case | Steps | Expected Result |
| :--- | :--- | :--- | :--- |
| **TC-C01** | Add Master Item | Go to **Manage → Master Items → + Add Master Item**. Enter unique Name, Location, Supplier, and Unit `Tub (5 lb)`. Save. | Modal closes, toast `"Added new item to master list"` appears, item count increments to `61`, and item appears in both Manage and Daily Count. |
| **TC-C02** | Duplicate Item Prevention | Click **+ Add Master Item** and enter an existing item name with different casing (e.g., `whole milk mozzarella loaf`). Save. | Inline validation error appears; duplicate is blocked; modal stays open. |
| **TC-C03** | **Edit Master Item (All Fields)** | Click **Edit** on an existing item. Change **Name**, **Stocking Location**, **Supplier**, and **Unit of Measure**. Click **Save Item**. Reload page. | Modal closes, `"Item updated"` toast displays, all 4 edited fields appear immediately in Manage, Daily Count (under the new location), and Orders (under the new supplier), and persist after reload. |
| **TC-C04** | **Blank Out Unit of Measure** | Click **Edit** on an item that has a unit (e.g., `Case`). Clear the **Unit of Measure** input completely so it is empty. Click **Save Item**. Reload page. | Save succeeds without reverting to `Case`; unit pill is omitted cleanly in Manage and Daily Count; unit remains blank after page reload. |
| **TC-C05** | Delete Master Item | Click **Delete** on a test item and confirm. | Item is removed from `state.items` and `localStorage`; total item count decrements. |

### Suite D: Manage Locations & Suppliers (Cascading Integrity)
| ID | Test Case | Steps | Expected Result |
| :--- | :--- | :--- | :--- |
| **TC-D01** | Add & Rename Location | In **Manage → Locations**, add `Patio Bar`, then rename `Walk-In Cooler` to `Main Walk-In Cooler`. | All 11 items previously in `Walk-In Cooler` automatically update to `Main Walk-In Cooler`; Daily Count navigation updates immediately. |
| **TC-D02** | Reassign & Delete Location | Click **Delete** on `Main Walk-In Cooler`, select `Dry Storage` as target, and click **Reassign & Delete**. | All items move to `Dry Storage`, `Main Walk-In Cooler` is removed, and zero orphaned items exist. |
| **TC-D03** | Add, Rename & Delete Supplier | Repeat add, cascading rename, and reassign-delete in **Manage → Suppliers**. | All assigned items and active order statuses cascade cleanly without breaking the Orders tab. |
| **TC-D04** | Minimum Entity Guard | Attempt to delete the final remaining location or supplier. | Error toast `"You must keep at least one..."` blocks deletion. |

### Suite E: Export Items, Import Items & Catalog Reset
| ID | Test Case | Steps | Expected Result |
| :--- | :--- | :--- | :--- |
| **TC-E01** | Button Labels Verification | Inspect the top-right action bar in **Manage**. | Buttons display **Export Items** and **Import Items** (no `CSV` label text). |
| **TC-E02** | Export Items Round-Trip | Edit an item to have a blank unit and custom shelf order, then click **Export Items**. Open downloaded `.csv` file. | File downloads with UTF-8 BOM, headers `Item Name,Stocking Location,Supplier,Unit`, preserved shelf sequence, and empty 4th column for blank-unit items. |
| **TC-E03** | Import Items Overwrite | Click **Import Items**, select the exported file (or `sample-barracos-stock.csv`), review summary modal, and click **Overwrite & Import**. | Master list, locations, and suppliers replace cleanly; blank units remain blank; daily reorder quantities reset to `0`. |
| **TC-E04** | Restore Default Catalog | Click **Restore Default Catalog** at the bottom of Master Items and confirm. | Catalog resets to the exact 60 default items, 7 locations, and 6 suppliers. |

### Suite F: Persistence & Offline PWA
| ID | Test Case | Steps | Expected Result |
| :--- | :--- | :--- | :--- |
| **TC-F01** | Hard Reload Persistence | Flag quantities, edit an item, reorder shelves, and press `Ctrl+R` / `Cmd+R`. | All quantities, item edits, blank units, and custom shelf positions restore identically. |
| **TC-F02** | Offline Mode (GitHub Pages) | Load over HTTPS, open DevTools → Network → set **Offline**, and reload page. | Service Worker serves cached app shell; all tabs, edits, and counts function offline without errors. |