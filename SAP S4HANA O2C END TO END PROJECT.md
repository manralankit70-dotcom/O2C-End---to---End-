# SAP S/4HANA Order-to-Cash (O2C) Implementation
## Integrated Configuration and Process Documentation — SAP SD, FI, MM and LE-WM

**Project environment:** SAP S/4HANA Training System  
**Business scenario:** Premier Agri Foods Pvt. Ltd.  
**Project scope:** Enterprise structure, master data, configuration, integration, transaction processing and troubleshooting  
**Implementation status:** Partially executed; final logistics and finance steps remain pending

---

## ◆ Executive Summary

This project documents the design and practical configuration of an integrated SAP S/4HANA Order-to-Cash (O2C) process for a dairy and food-products distribution business scenario.

The project brings together four SAP functional areas:

- **SAP Sales and Distribution (SD):** customer sales processing, sales documents, pricing, delivery and billing.
- **SAP Financial Accounting (FI):** chart of accounts, G/L master data, customer reconciliation, posting periods and automatic account determination.
- **SAP Materials Management (MM):** material master data, inventory management and goods movements.
- **SAP Logistics Execution – Warehouse Management (LE-WM):** warehouse structure, storage bins, stock quants, transfer orders and warehouse movements.

The documentation starts with enterprise structure and configuration prerequisites, then explains master data and the intended business process from customer inquiry through incoming payment.

**Implementation transparency:** The supplied project records confirm selected configuration and master-data activities, an MM goods movement and a WM quant. Outbound delivery, final picking/transfer-order completion, Post Goods Issue (PGI), billing and incoming customer payment have not yet been demonstrated as successfully completed. These stages are therefore identified as pending, not as completed project results.

## ◆ Business Scenario and Organizational Context

The training scenario represents a dairy/FMCG company distributing finished products to business customers.

| Business element | Project value |
|---|---|
| Company / company code | `PR01` |
| Company description | Premier Agri Foods Pvt. Ltd. |
| Sales organization | `PR01` |
| Distribution channel | `P1` |
| Division | `P1` |
| Sales area | `PR01 / P1 / P1` |
| Plant | `PR01` — Bareilly Plant |
| Storage location | `ST01` — Bareilly Storage |
| Warehouse | `WR1` |
| Example customer | Sharma Foods |
| Customer number recorded in the workbook | `1000580` |
| Example material | Whole Milk Powder 10 KG Bag |
| Material number | `WMP-001` |
| Material type recorded in the workbook | `FERT` |
| Base unit recorded in the workbook | `PC` |

These values are taken from the supplied project material and screenshots. Validate them in the training client before reusing them in another SAP system.

## ◆ Project Scope and Completion Status

| Workstream | Activities covered | Status |
|---|---|---|
| Enterprise structure | Company, company code, sales organization, distribution channel, division, plant, storage location, shipping point and warehouse relationships | Documented; validate assignments in client |
| FI configuration | Chart of accounts, account groups, G/L accounts, fiscal year, posting periods, document types and number ranges | Documented; validate configuration and postings |
| MM master data and inventory | Material master and opening-stock movement | Material document recorded |
| WM configuration | Warehouse assignment, storage type/bin, quant and transfer-order processing | Partially executed; destination-bin issue remains |
| SD master data and configuration | Customer, sales document types, item categories, schedule lines, partner determination and pricing | Documented; end-to-end testing pending |
| Outbound delivery | Delivery creation and picking | Pending validation |
| PGI | Goods issue posting and inventory/financial impact | Pending |
| Billing | Customer invoice and FI integration | Pending |
| Incoming payment | Payment posting and customer open-item clearing | Pending |

A configuration entry in a workbook is not, by itself, proof that the setting was saved or tested. For each completed activity, retain a screenshot, transaction/document number or other system confirmation.

## ▸ Enterprise Structure

### Organizational design

The organizational structure recorded for this scenario is:

```text
Company: PR01
└── Company Code: PR01
    ├── Plant: PR01 — Bareilly Plant
    │   ├── Storage Location: ST01 — Bareilly Storage
    │   │   └── Warehouse: WR1
    │   └── Storage Location: ST02 — Plant Storage
    │       └── Warehouse: WR2
    └── Sales Organization: PR01 — Domestic Sales
        └── Distribution Channel: P1 — Retail
            └── Division: P1 — Powder
                └── Sales Area: PR01 / P1 / P1
                    ├── Sales Offices: 10, 20
                    └── Sales Groups: 10, 20
```

### Definitions and assignments

The following transaction codes are recorded in the supplied workbook. Some entries require confirmation in the actual training client; do not assume every workbook code is correct for every S/4HANA release.

| Configuration activity | Value / example | T-code recorded |
|---|---|---|
| Define company | `PR01` | `OX15` |
| Define company code | `PR01` | `OX02` |
| Assign company code to company | `PR01` → `PR01` | `OX16` |
| Assign plant to company code | `PR01` → `PR01` | `OX18` |
| Define plant | `PR01` | `OX10` |
| Define storage location | `ST01`, `ST02` | `OX09` |
| Define sales organization | `PR01` | `OVX5` |
| Assign sales organization to company code | `PR01` → `PR01` | `OVX3` |
| Define distribution channel | `P1` | `OVXI` |
| Assign distribution channel to sales organization | `PR01` / `P1` | `OVXK` |
| Define division | `P1` | `OVXB` |
| Assign division to sales organization | `PR01` / `P1` | `OVXA` |
| Define / maintain sales area | `PR01 / P1 / P1` | `OVXG` |
| Define sales office | `10`, `20` | `OVX1` |
| Define sales group | `10`, `20` | `OVXC` — verify |
| Assign sales office / sales group | As designed | `OVXM` / `OVXJ` — verify |
| Assign sales organization, distribution channel and plant | `PR01`, `P1`, `PR01` | `OVX6` |
| Define shipping point | `1101`, `1102` | `OVXD` — verify |
| Warehouse assignment | `PR01/ST01` → `WR1`; `PR01/ST02` → `WR2` | `SM30`, view `V_T320` |
| Permit sales document types for sales area | Sales area `PR01/P1/P1` | `OVAZ` — verify |

**Configuration control:** Before publishing screenshots of IMG activities, capture the activity title and the saved entries. Transaction-code names and availability can vary by release, installed components and user authorization.

## ▸ SAP FI Configuration

### Chart of accounts and account groups

| Setting | Project value | T-code |
|---|---|---|
| Chart of accounts | `YNT` | `OB13` |
| Assign chart of accounts to company code/company | Confirm `YNT` assignment for `PR01` | `OB62` — validate |
| Define G/L account groups | `AST`, `LIA`, `CAP`, `REV`, `EXP` | `OBD4` |

Account-group ranges recorded in the workbook:

| Account group | Description | From | To |
|---|---|---:|---:|
| `AST` | Assets | 100000 | 199999 |
| `LIA` | Liabilities | 200000 | 299999 |
| `CAP` | Capital and reserves | 300000 | 399999 |
| `REV` | Revenue | 400000 | 499999 |
| `EXP` | Expenses | 500000 | 599999 |

### G/L accounts recorded

| G/L account | Description in project data | Intended role / validation required |
|---:|---|---|
| `100000` | Bank | Bank G/L |
| `110000` | Inventory | Inventory balance |
| `120000` | Reconciliation account | Customer reconciliation account; confirm account type and control settings |
| `115000` | Opening stock clearing | Confirm correct offsetting use for the configured movement |
| `210000` | GR/IR clearing | Goods receipt / invoice receipt clearing |
| `300000` | Capital and reserves | Equity |
| `135000` | Input GST | Input tax |
| `415000` | Sales revenue | Revenue |
| `500000` | Cost of goods sold | COGS |
| `510000` | Freight expense | Freight expense |
| `410000` | Bank income account | Description and business purpose require confirmation |

Maintain G/L master data using the appropriate chart-level and company-code-level process available in the system (for example, `FSP0` and `FS00`). Verify the account currency, field status, account group, open-item management, reconciliation-account setting and tax category as appropriate.

### Fiscal year and posting periods

| Activity | T-code | Project note |
|---|---|---|
| Define fiscal year variant | `OB29` | Workbook refers to April–March; verify actual period configuration |
| Assign fiscal year variant to company code | `OB37` | Confirm assignment to `PR01` |
| Define posting period variant | `OBBO` | Create the posting-period variant |
| Assign posting period variant | `OBBP` | Assign to `PR01` |
| Open / close posting periods | `OB52` | Maintain permitted periods and account types |
| Define field status variant | `OBC4` | Configure field status groups |
| Assign field status variant | `OBC5` | Assign to company code |
| Maintain company-code global parameters | `OBY6` | Review company-code controls |
| Maintain retained earnings account | `OB53` | Assign valid retained earnings account |

The posting date used in a transaction must fall within an open posting period. The fiscal year variant and posting-period variant are separate configuration objects.

### FI document types and number ranges

Document types recorded:

| Document type | Description |
|---|---|
| `SA` | G/L posting |
| `DR` | Customer invoice |
| `DZ` | Customer payment |
| `DG` | Customer credit memo |
| `KR` | Vendor invoice |
| `KZ` | Vendor payment |

- Maintain document types: `OBA7`.
- Maintain FI document number ranges: `FBN1`.
- Confirm that each document type is assigned to the intended number-range interval and fiscal year.

### Customer reconciliation and automatic account determination

The workbook records customer `1000580` with reconciliation account `120000`. Confirm that this G/L is configured as a customer reconciliation account and is assigned in the customer company-code data.

For MM inventory postings, the workbook records a proposed `GBB/BSA` account assignment to G/L `115000`, with valuation class `7920`. This must be tested against the actual movement type and generated accounting document. Review the applicable `OBYC` transaction key, general modification, valuation grouping code, valuation class and G/L. Inventory postings commonly also require the relevant inventory key, such as `BSX`.

For SD billing, revenue account determination must be configured and tested (commonly maintained through `VKOA`). Confirm the chart of accounts, sales organization/account assignment group, customer account assignment group, material account assignment group and account key combination.

## ▸ GST and Pricing-Related Tax Configuration

The workbook records the following custom tax condition types and account keys:

| Tax component | Condition type | Account key |
|---|---|---|
| IGST | `ZOIG` | `ZOI` |
| CGST | `ZOCG` | `ZOC` |
| SGST | `ZOSG` | `ZOS` |
| UTGST | `ZOUG` | `ZOU` |

Relevant configuration transactions recorded:

| Activity | T-code |
|---|---|
| Condition table | `V/03` |
| Access sequence | `V/07` |
| Condition type | `V/06` |
| Pricing procedure | `V/08` |
| Condition record | `VK11` |
| Pricing procedure determination | `OVKK` |
| Tax code maintenance | `FTXP` |

Tax configuration is not complete merely because condition types and account keys exist. Verify tax procedure assignment, condition records, customer/material tax classifications, pricing-procedure placement and tax G/L account determination. Test both intra-state and inter-state cases and inspect the resulting FI accounting lines. Verify HSN classification against the applicable product and current official tariff before using it in a live process.

## ▸ Master Data

### Customer master

Create or maintain the customer using Business Partner transaction `BP` and the relevant customer roles:

- `FLCU00` — Customer (Financial Accounting).
- `FLCU01` — Customer (Sales and Distribution).

Customer data recorded:

| Field | Value |
|---|---|
| Customer name | Sharma Foods |
| Customer number | `1000580` |
| Sales area | `PR01 / P1 / P1` |
| Customer pricing group | `01` |
| Delivering plant | `PR01` |
| Reconciliation account | `120000` |
| Payment terms | `1` — verify key and description |

Verify partner functions, shipping conditions, tax classification, account assignment group, payment terms, sales-area data and company-code data.

### Material master

Create and extend the material using `MM01`; display using `MM03`.

| Field | Value |
|---|---|
| Material | `WMP-001` |
| Description | Whole Milk Powder 10 KG Bag |
| Material type | `FERT` |
| Base unit of measure | `PC` |
| Plant | `PR01` |
| Storage location | `ST01` |
| Valuation class | `7920` — verify in Accounting view |

Maintain the views required by the business process, including Basic Data, Sales, Sales: General/Plant, MRP, Plant/Storage and Accounting. Check item category group, loading group, transportation group, availability-check group, tax classification and delivering plant.

## ▸ MM Inventory Posting — Posting Details and Reconciliation

The supplied SAP screenshot shows the following material-document information:

| Field | Value shown |
|---|---|
| Material document | `4900006776` |
| Material document year | `2026` |
| Movement type | `561` |
| Material | `WMP-001` |
| Plant | `PR01` |
| Storage location | `ST01` |
| Quantity displayed in document screenshot | `1.000 PC` |
| Special stock indicator | `B` |
| Customer | `1000580` |

The workbook separately records a quantity of `10000`. Reconcile this difference using the posted material document and its unit of measure before reporting a final quantity.

**Stock-ownership note:** The quant screenshot shows special stock indicator `B` and customer `1000580`. In standard SAP terminology, `B` denotes customer consignment stock. This is not interchangeable with ordinary company-owned unrestricted stock. For a standard sales order, verify the required unrestricted stock category. If the intended scenario is customer consignment, execute the appropriate consignment process.

In the training client, `MB03` was reported as unavailable. Use the available material-document display function in `MIGO`, or the material-document list/report provided by the system.

## ▸ LE-WM Configuration and Warehouse Processing

Warehouse information visible in the supplied SAP records:

| Field | Value |
|---|---|
| Warehouse number | `WR1` |
| Plant / storage location | `PR01 / ST01` |
| Interim storage type | `998` |
| Interim storage bin | `AUFNAHME` |
| Quant number displayed | `2` |
| Second warehouse assignment | `PR01 / ST02` → `WR2` |

The project history records configuration of warehouse movement type settings and warehouse-specific quant/transfer-order number ranges. Verify the number-range object, warehouse subobject, interval and assignment in the actual client before documenting the setup as finalized.

### Transfer-order destination-bin error

The supplied error message states:

`Storage bin BULK-002 in storage type 004 does not exist`  
**Message:** `L3004`

This indicates that the destination bin entered for the transfer order is not found under the specified warehouse/storage type. It does not establish that section `01` should be removed.

Recommended checks:

1. Confirm warehouse `WR1` and storage type `004` exist.
2. Display the storage type settings and confirm whether section `01` is required or valid.
3. Display destination bin `BULK-002` using the bin-display function available in the system (for example, `LS03N`).
4. Verify that the bin exists under warehouse `WR1`, storage type `004` and the correct section.
5. If it does not exist, create the intended bin using the appropriate bin-maintenance transaction or select an existing valid bin.
6. Confirm that the requested quantity is available in the source quant.
7. Create the transfer order using the process configured for the warehouse, then confirm it using the applicable confirmation transaction (for example, `LT12`).

A WM transfer order moves stock between warehouse locations. It is not the same posting as SD Post Goods Issue. Delivery-based picking and PGI require the outbound delivery and warehouse integration statuses to be correct.


## ◆ Customer and Material Master Data Catalogue

This section separates **master data recorded in the supplied implementation workbook** from **additional sample records proposed to expand the GitHub demonstration**. The proposed records are illustrative only; they must be created and tested in the SAP training client before being described as implemented.

### Customer master — implemented master data

| Customer name | Customer number | Sales area | Pricing group | Plant | Reconciliation G/L |
|---|---:|---|---|---|---:|
| Sharma Foods | `1000580` | `PR01 / P1 / P1` | `01` | `PR01` | `120000` |

The workbook currently documents one customer master record. No other customer names or customer numbers were supplied as implemented records.

### Additional sample customers — proposed test data

The following sample customers can be used to test different customer groups, sales scenarios and pricing records. These are **not confirmed existing SAP customer masters**.

| Proposed customer | Suggested account number* | Business type | Suggested sales area | Test purpose |
|---|---|---|---|---|
| Sharma Foods | `1000580` | Distributor | `PR01 / P1 / P1` | Existing workbook example |
| City Dairy Distributors | `1000581` | Distributor | `PR01 / P1 / P1` | Standard order and delivery |
| Fresh Mart Retail | `1000582` | Retail chain | `PR01 / P1 / P1` | Customer-specific pricing |
| Sunrise Food Services | `1000583` | Institutional buyer | `PR01 / P2 / P1` | Institutional sales channel |
| National Bulk Traders | `1000584` | Bulk buyer | `PR01 / P3 / P1` | Bulk quantity pricing |
| Green Valley Foods | `1000585` | Distributor | `PR01 / P1 / P1` | Partial delivery and payment test |

*Suggested account numbers are examples only. Use the number range and account-group settings configured in the SAP client; SAP may assign different numbers automatically.*

### Material master — implemented master data

| Material description | Material number | Material type | Base unit | Plant | Storage location |
|---|---|---|---|---|---|
| Whole Milk Powder 10 KG Bag | `WMP-001` | `FERT` | `PC` | `PR01` | `ST01` |

The workbook currently documents one material master record. The posted-stock record also refers to `WMP-001`.

### Additional sample materials — proposed test data

The following products extend the dairy/FMCG scenario and provide a broader dataset for testing material determination, pricing, availability, delivery and billing. They are **proposed sample materials, not confirmed existing material masters**.

| Proposed material | Description | Suggested material type | Suggested base unit | Test purpose |
|---|---|---|---|---|
| `WMP-001` | Whole Milk Powder 10 KG Bag | `FERT` | `PC` | Existing workbook example |
| `GHEE-001` | Pure Cow Ghee 1 Litre | `FERT` | `PC` | Standard sales and pricing |
| `GHEE-002` | Pure Cow Ghee 5 Litre Tin | `FERT` | `PC` | Quantity-based pricing |
| `DAHI-001` | Fresh Dahi 1 KG Pack | `FERT` | `PC` | Batch/expiry-sensitive product scenario |
| `PANEER-001` | Fresh Paneer 1 KG Pack | `FERT` | `PC` | Availability and delivery test |
| `MILK-001` | Full Cream Milk 1 Litre Pack | `FERT` | `PC` | Retail sales scenario |
| `RABRI-001` | Rabri 500 GM Pack | `FERT` | `PC` | Pricing and tax scenario |
| `SWEET-001` | Gulab Jamun 1 KG Pack | `FERT` | `PC` | Multi-material order scenario |

**Master-data design note:** Confirm the correct material type, base unit, alternative units, batch management, shelf-life data, tax classification, HSN/SAC, valuation class, item category group and sales views with the actual business requirements. The sample descriptions and codes are demonstration data and are not a substitute for approved product master data.

### Suggested customer–material test matrix

| Test case | Customer | Material | Scenario |
|---|---|---|---|
| Standard distributor sale | `1000580` | `WMP-001` | Existing project scenario |
| Customer-specific price | `1000582` | `GHEE-001` | Customer/material condition record |
| Institutional sale | `1000583` | `PANEER-001` | Alternate distribution channel |
| Bulk sale | `1000584` | `GHEE-002` | Quantity-based price test |
| Multi-item sales order | `1000581` | `WMP-001`, `RABRI-001`, `SWEET-001` | Multiple line items and delivery |
| Partial delivery | `1000585` | `MILK-001` | Confirm partial-delivery controls and stock availability |

### Creating and validating the additional master records

**Customer creation / extension**

- Use `BP`.
- Create or extend the customer with the required FI and SD roles (`FLCU00` and `FLCU01`).
- Maintain company-code data, reconciliation account, payment terms, sales area, partner functions, shipping conditions, tax classification and account assignment group.
- Save and record the actual SAP-assigned customer number.

**Material creation / extension**

- Use `MM01` to create the material or extend an existing material to the required plant/sales area.
- Maintain the required Basic Data, Sales, Sales: General/Plant, MRP, Plant/Storage and Accounting views.
- Verify base unit, item category group, loading group, transportation group, availability-check group, tax classification and valuation class.
- Save and record the actual SAP material number.

**Publication standard:** Move a proposed record into the “implemented master data” table only after it has been created, saved and checked in the SAP client (for example, using `BP` / `MM03`). Include a screenshot or other supporting file in the repository.

## ▸ SAP SD Configuration

### Sales document types

The workbook records the following document types and descriptions:

| Document type | Business process |
|---|---|
| `IN` | Inquiry |
| `QT` | Quotation |
| `OR` | Standard order |
| `RE` | Returns order |
| `KB` | Consignment fill-up |
| `KE` | Consignment issue |
| `KR` | Consignment return |
| `KA` | Consignment pick-up |

Maintain sales document types in `VOV8`. Verify document category, number range, reference settings, delivery/billing blocks and other control fields.

### Item categories and schedule lines

Item categories recorded in the workbook:

| Item category | Description |
|---|---|
| `TAN` | Standard order item |
| `TANN` | Free-of-charge item |
| `REN` | Returns item |
| `KBN` | Consignment fill-up |
| `KEN` | Consignment issue |
| `KRN` | Consignment return |
| `KAN` | Consignment pick-up |

The workbook also records schedule-line examples `CP`, `CN` and `DN`. Verify the actual schedule-line determination and controls, including movement type, availability check, transfer of requirements and delivery relevance.

Maintain item-category determination in `VOV4` and schedule-line categories/determination in the relevant SD configuration activities. Confirm the values in the training client rather than relying solely on the workbook labels.

### Partner determination

| Partner function | Meaning |
|---|---|
| `SP` | Sold-to party |
| `SH` | Ship-to party |
| `BP` | Bill-to party |
| `PY` | Payer |

Confirm that the customer master contains the required partner functions and that the correct partner-determination procedures are assigned.

### Pricing

Pricing information recorded in the workbook:

| Pricing object | Value |
|---|---|
| Standard base-price condition type | `PR00` |
| Standard pricing procedure reference | `RVAA01` |
| Custom condition type | `YR00` |
| Custom pricing procedure | `YVAA01` |
| Custom access sequence | `YR00` |
| Condition table — Customer + Material | `504` |
| Condition table — Sales organization + Material | `505` |
| Condition table — Material | `507` |

The workbook also refers to a standard `PR00` access sequence. Preserve standard SAP objects where possible; create customer-specific copies for custom business requirements. Arrange access records from the most specific key combination to the more general one, and verify that each condition table contains the intended fields.

For price-list-based pricing, the relevant price-list field must be part of the condition-table key and maintained in customer sales-area master data. A material-only condition table does not, by itself, implement price-list pricing.

Pricing validation sequence:

1. Confirm condition table fields and key combination.
2. Confirm the access sequence contains the required accesses in the correct order.
3. Confirm the condition type references the intended access sequence.
4. Confirm the pricing procedure includes the condition type at the correct step and counter.
5. Confirm pricing procedure determination in `OVKK`.
6. Create valid condition records using `VK11`.
7. Test the sales order and review the pricing analysis to identify which access and condition record were found.

## ◆ End-to-End O2C Process

```text
Customer requirement
        |
        v
Inquiry (VA11)
        |
        v
Quotation (VA21)
        |
        v
Sales Order (VA01)
        |
        v
Outbound Delivery (VL01N)
        |
        v
Warehouse Picking / Transfer Order
        |
        v
Post Goods Issue (VL02N)
        |
        v
Customer Billing (VF01)
        |
        v
Incoming Payment (F-28)
        |
        v
Customer Open-Item Clearing
```

### Inquiry

Create an inquiry using `VA11`. Enter the sales area, customer, material, requested quantity and relevant dates. Save the document and record its number.

### Quotation

Create a quotation using `VA21`, preferably with reference to the inquiry. Verify validity dates, pricing, quantity and customer details. Save and record the quotation number.

### Sales order

Create a standard order using `VA01` and order type `OR`. Where appropriate, create it with reference to the quotation. Verify partner functions, material, plant, shipping point, schedule line, ATP result, pricing and tax. Resolve the incompletion log before saving.

### Outbound delivery

Create the outbound delivery with reference to the sales order using `VL01N` or the delivery due-list process available in the system. Verify shipping point, delivery quantity, plant, storage location, picking relevance and warehouse status. Save and record the delivery number.

### Warehouse picking

Review the delivery's warehouse status and any transfer requirement created by the system. Create and confirm the transfer order using the process configured for the warehouse. Confirm that the picked quantity is reflected in the delivery.

### Post Goods Issue — Pending

After picking is complete, open the delivery in `VL02N`, verify quantities and status, and post goods issue. Then verify:

- The material document generated by PGI.
- The inventory reduction.
- The corresponding accounting document.
- The inventory and COGS G/L postings.

The exact accounts depend on the material valuation class, movement type, account grouping and `OBYC` configuration.

### Billing — Pending

Create the billing document using `VF01` with reference to the PGI-complete delivery, or use the configured billing due list. Verify payer, billing date, pricing, GST and billing status. After saving, inspect the FI accounting document and verify customer receivable, revenue and tax postings.

### Incoming customer payment — Pending

Use `F-28` to post the incoming payment. Enter company code, posting/document dates, currency, bank G/L, amount and customer. Select the correct open invoice and verify that the amount is fully allocated or that any partial/residual difference is handled according to the exercise design.

After posting, review customer line items using `FBL5N` or the equivalent S/4HANA app/report and confirm the invoice clearing status.

**Bank reconciliation distinction:** Posting an incoming payment in `F-28` does not, by itself, demonstrate electronic bank-statement import or bank reconciliation. If required, document bank-statement processing as a separate activity.

## ◆ How the SAP Modules Integrate

| Business event | Integration result |
|---|---|
| Sales order saved | SD determines partners, plant, shipping data, pricing, tax and schedule lines from configuration and master data |
| Delivery created | SD creates a delivery referencing the sales order and transfers relevant shipping data |
| WM transfer order confirmed | WM updates warehouse quant/bin quantities according to the configured warehouse process |
| PGI posted | Inventory is reduced and the goods-issue accounting document is generated |
| Billing posted | FI receives customer receivable, revenue and tax postings from SD billing |
| Incoming payment posted | FI posts the bank/customer transaction and clears the selected customer open item |
| Document flow reviewed | SAP links preceding and subsequent documents for traceability |

SAP automates these results only when configuration, master data, stock eligibility, posting periods and account determination are correctly maintained.

## ◆ Troubleshooting Register

The following register combines issues recorded in the workbook and issues shown in the SAP screenshots. Where the exact cause has not been proven, the recommended action is a diagnostic check rather than an assumed fix.

| Module | Error / symptom | Diagnostic checks and corrective action |
|---|---|---|
| SD | Sales area not accepted | Confirm sales organization/distribution channel/division assignments and sales-area definition |
| SD | Sales document type not allowed | Verify that the document type is permitted for the relevant sales area |
| SD | Plant not determined | Check sales-area/plant assignment and customer/material master data |
| SD | Shipping point not determined | Verify shipping condition, loading group, delivering plant and shipping-point determination |
| SD | Pricing not found | Review condition record, access sequence, key fields, validity dates and pricing analysis |
| SD | Billing not possible | Verify delivery PGI status, billing block, copy control and billing relevance |
| FI | G/L account creation or assignment error | Confirm chart of accounts, account group, company-code extension and account-control data |
| FI | Retained earnings error | Verify retained earnings account assignment and P&L account settings |
| FI | Posting period closed | Check posting date and permitted account types/periods in `OB52` |
| FI | Number range error | Verify fiscal-year interval and document-type assignment |
| FI | Billing not transferred to accounting | Check billing accounting status, revenue determination, tax accounts and G/L validity |
| MM | Movement type 561 posting error | Read the complete error; check movement-type settings, posting period, material valuation and `OBYC` |
| MM | Automatic account determination error | Check transaction key, general modification, valuation class and G/L assignment |
| MM | Material not found / view missing | Verify material existence and extension to the required plant/sales area |
| WM | WM movement type 561 not allowed for WR1 | Verify IM-to-WM movement-type mapping and warehouse movement-type settings |
| WM | Quant number-range error | Verify quant number-range object, warehouse subobject, interval and assignment |
| WM | Transfer-order number-range error | Verify warehouse-specific transfer-order number-range settings |
| WM | `L3004` — destination bin does not exist | Confirm destination bin exists under the specified warehouse, storage type and section |
| WM | `L3010` — check your entries | Read the long text and validate source/destination type, section, bin, quantity and quant |
| WM | No inventory-count data exists | This message indicates no physical-inventory count data for that request; it does not prove that stock is absent |
| MM/WM | Stock shown as customer stock | Check special-stock indicator and ownership; customer consignment stock is not ordinary unrestricted stock |

### Specific WM error: `L3004`

The screenshot shows the message:

`Storage bin BULK-002 in storage type 004 does not exist`

The appropriate correction is to verify the bin master record for warehouse `WR1`, storage type `004` and the required section. Create the intended bin if it is genuinely missing, or use an existing valid destination bin. Do not remove section `01` simply because it appears in the transfer-order screen; first confirm the storage-type configuration.

### Specific stock-ownership check

The quant display shows special stock indicator `B` and customer `1000580`. Confirm whether the intended sales process is standard company-owned stock or customer consignment. This stock-category distinction must be resolved before testing a standard outbound delivery.

## ◆ Transaction-Code Reference

| Functional area | T-code | Purpose |
|---|---|---|
| Customer / BP | `BP` | Create or maintain business partner |
| Material master | `MM01`, `MM02`, `MM03` | Create, change and display material |
| Goods movement | `MIGO` | Post/display goods movements and material documents |
| Stock overview | `MMBE` | Display stock by organizational level |
| Inquiry | `VA11`, `VA13` | Create / display inquiry |
| Quotation | `VA21`, `VA23` | Create / display quotation |
| Sales order | `VA01`, `VA03` | Create / display sales order |
| Outbound delivery | `VL01N`, `VL02N`, `VL03N` | Create, change and display delivery |
| Billing | `VF01`, `VF03` | Create / display billing document |
| Incoming payment | `F-28` | Post incoming customer payment |
| Customer line items | `FBL5N` | Display customer open/cleared items |
| Condition table | `V/03` | Define condition table |
| Access sequence | `V/07` | Define access sequence |
| Condition type | `V/06` | Define condition type |
| Pricing procedure | `V/08` | Maintain pricing procedure |
| Condition record | `VK11` | Create condition record |
| Pricing procedure determination | `OVKK` | Determine pricing procedure |
| Sales document type | `VOV8` | Configure sales document types |
| Item category | `VOV4` | Configure item-category determination |
| FI chart of accounts | `OB13` | Define chart of accounts |
| G/L master | `FS00`, `FSP0` | Maintain G/L accounts |
| MM account determination | `OBYC` | Configure automatic inventory account determination |
| SD revenue account determination | `VKOA` | Configure revenue account determination |
| Posting periods | `OB52` | Open and close FI posting periods |
| FI number ranges | `FBN1` | Maintain FI document number ranges |
| Warehouse bin display | `LS03N` | Display storage bin (if available) |
| WM transfer order | `LT01`, `LT12` | Create / confirm transfer order (process dependent) |
| WM stock by material | `LS24` | Display WM stock by material (if available) |
| Warehouse assignment | `SM30`, view `V_T320` | Maintain plant/storage-location/warehouse assignment |

Transaction availability depends on the installed S/4HANA components, release, authorization profile and training-system design. Where a transaction is unavailable, use the equivalent app or report available in the client.

## ◆ Recommended Repository Structure

```text
sap-s4hana-o2c-premier-agri/
├── README.md
├── docs/
│   ├── 01-business-scenario.md
│   ├── 02-enterprise-structure.md
│   ├── 03-fi-configuration.md
│   ├── 04-mm-master-data-and-inventory.md
│   ├── 05-wm-configuration-and-warehouse-process.md
│   ├── 06-sd-configuration-and-pricing.md
│   ├── 07-end-to-end-o2c-process.md
│   ├── 08-troubleshooting-register.md
│   └── 09-test-results-and-completion-status.md
├── screenshots-and-records/
│   ├── enterprise-structure/
│   ├── fi/
│   ├── mm/
│   ├── wm/
│   └── sd/
└── data/
    └── configuration-workbook.xlsx
```

Before making the repository public, remove or mask personal information, customer-sensitive information, credentials, system IP addresses, access URLs and confidential company data. Use representative training data where necessary.

## ◆ Remaining Activities and Acceptance Checklist

The project can be described as a validated end-to-end O2C implementation only after the following steps have been executed and confirmed in the SAP system:

- [ ] Confirm stock ownership and availability for the selected sales process.
- [ ] Resolve the WM destination-bin issue.
- [ ] Complete and confirm the relevant warehouse transfer order.
- [ ] Create and save inquiry, quotation and sales order.
- [ ] Create outbound delivery and verify delivery status.
- [ ] Complete picking and post goods issue.
- [ ] Record the PGI material document and accounting document.
- [ ] Create billing and verify FI customer, revenue and tax postings.
- [ ] Post incoming payment and verify customer-item clearing.
- [ ] Verify the complete document flow from sales order through payment.
- [ ] Add screenshots and document numbers for project documentation.

## ◆ Conclusion

This project documents practical SAP S/4HANA configuration and integration work across SD, FI, MM and LE-WM for a dairy/FMCG distribution scenario. It explains how organizational structure, master data, pricing, inventory, warehouse execution and financial account determination work together to support the O2C lifecycle.

The project status is reported transparently: the documented configuration and opening-stock activities form the current implementation baseline, while final delivery execution, PGI, billing and incoming payment remain pending validation. Completing those steps and attaching system screenshots and document details will provide a stronger, auditable portfolio project.

---

## ◆ Project Information

**Project:** SAP S/4HANA Integrated Order-to-Cash (O2C)  
**Business scenario:** Premier Agri Foods Pvt. Ltd.  
**Modules:** SAP SD, FI, MM and LE-WM  
**Environment:** SAP S/4HANA training system  
**Purpose:** Functional learning, configuration practice, process integration and troubleshooting documentation

*Disclaimer: This is an educational training project. Configuration values and transaction codes must be validated in the target SAP release and client before use in a live business environment.*
