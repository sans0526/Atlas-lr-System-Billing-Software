# ARS Atlas Roadways – LR Entry & Print System

> **Client Live Project Documentation**
> Web‑based logistics LR (Lorry Receipt) entry, billing classification, and pre‑printed form alignment printing system.

---

## 1. Project Overview

This project is a **transport/logistics office automation system** designed for a road transport company to replace handwritten LR (Lorry Receipt) books while **still using their existing pre‑printed stationery**.

The system allows a booking clerk to:

* Enter consignor & consignee details
* Record parcel/article information
* Select billing type (PAID / TO‑PAY / TBB / MEMO)
* Automatically place values in exact positions
* Print directly onto a **pre‑printed physical LR slip (210mm × 165mm)**

So instead of printing a full page — the software prints only the required text fields exactly where blanks exist on the company’s already printed LR forms.

This is not a normal invoice generator.
It is a **precise print‑alignment software**.

---

## 2. Core Problem This Project Solves

Transport companies in India still use:

* Pre‑printed LR books
* Rubber stamps
* Handwritten entries

Problems faced by the client:

* Writing errors
* Miscalculations
* Slow booking counter
* Duplicate LR copies hard to maintain
* Staff handwriting issues
* Difficult to search records

This software digitizes entry **WITHOUT changing their paper system**.

That means:

> The physical paper remains same — only writing is replaced by computer printing.

---

## 3. System Workflow (Real Office Usage)

1. Booking clerk opens system dashboard
2. Selects LR type (PAID / TO‑PAY / TBB / MEMO)
3. Fills booking form
4. Inserts pre‑printed LR slip into printer
5. Clicks PRINT
6. System prints values exactly inside blank boxes

Result: Perfect printed LR within 5 seconds.

---

## 4. Technology Stack

| Component     | Technology                                                                |
| ------------- | ------------------------------------------------------------------------- |
| Frontend      | HTML5 + CSS3 + Vanilla JavaScript                                         |
| Layout System | Absolute positioning print layout                                         |
| Print Engine  | html2pdf.js                                                               |
| UI Design     | Custom CSS (no framework)                                                 |
| Data Storage  | MySQL (internal use – schema and credentials not included in public repo) |
| Output        | Printer‑aligned overlay printing                                          |

**Important:**
This project intentionally avoids database because client required a simple counter PC system.

### Database (Confidential)

The production client deployment uses a **MySQL database** to store LR entries, booking records, and reports.

For security reasons, the following are intentionally NOT included in this public repository:

* Database schema
* Table structure
* Connection strings
* Credentials

This repository only contains the application interface and printing modules.

---

## 5. Folder Structure

```
final atlas done/
│
├── index.html                 → Main dashboard
├── PAID.html                  → Paid booking LR entry
├── TOPAY.html                 → To‑Pay booking LR entry
├── TBB.html                   → To‑Be‑Billed booking entry
├── memo.html                  → Memo / internal movement slip
│
├── images/
│   └── a_r_s.jpeg             → Company logo
│
├── print-templates/
│   ├── PAID.png               → Background alignment reference
│   ├── TOPAY.png              → Background alignment reference
│   ├── TBB.png                → Background alignment reference
│   ├── memo.jpeg              → Memo alignment reference
│   └── QR.jpeg                → QR area reference
```

---

## 6. Dashboard (index.html)

The dashboard is the **navigation hub** of the entire system.

### What it does

* Displays company identity
* Shows LR operation categories
* Allows operator to choose type of booking

### Sections

#### Header

* Company logo
* Transport company name
* Office details

#### Sidebar Navigation

Buttons available:

* PAID
* TO PAY
* TBB
* MEMO

Each button opens a separate LR entry module.

#### Dashboard Cards

Each card represents a booking workflow category.

Purpose:
Quick selection during counter booking rush hours.

---

## 7. LR Entry Modules (Very Important Section)

There are **four operational pages**.

Each page represents a real logistics billing category.

---

### 7.1 PAID (PAID.html)

Used when:

> Sender pays full freight amount at booking time.

#### Clerk enters:

* Consignor (Sender)
* Consignee (Receiver)
* From city
* Destination city
* Number of packages
* Article description
* Weight
* Freight amount
* Charges

#### System action

After clicking print:

* Values are mapped to fixed coordinates
* html2pdf generates print layout
* Printer prints over pre‑printed PAID LR slip

The background template (`print-templates/PAID.png`) is only a **reference alignment guide**.
It is not printed in final output.

---

### 7.2 TO‑PAY (TOPAY.html)

Used when:

> Receiver pays freight at destination office.

Difference from PAID:

* Freight not collected at booking
* Marked as payable at delivery branch

The page structure is almost same but printed markings differ on slip.

---

### 7.3 TBB – To Be Billed (TBB.html)

Used when:

> Corporate customer has monthly billing account.

Example:
Factories, wholesalers, distributors.

Instead of cash payment:

* Freight added to company ledger
* Billed at month end

So LR shows **TBB marking** instead of amount collected.

---

### 7.4 MEMO (memo.html)

Internal transfer slip.

Used for:

* Branch stock movement
* Office to office parcel transfer
* Internal shipment tracking

No payment involved.

---

## 8. Print Alignment System (MOST CRITICAL PART)

### Paper Size

**210mm × 165mm**
(Custom transport LR paper — not A4)

### How Printing Works

The company already prints stationery in printing press.
The software prints only text values on blank spaces.

This is achieved using:

* Absolute CSS positioning
* Fixed pixel mapping
* Printer scaling disabled

### Required Printer Settings

Must be configured in OS printer dialog:

* Paper size: Custom 210mm × 165mm
* Scaling: 100%
* Margins: None
* Fit to page: OFF
* Center: OFF

If any of these wrong → text shifts from boxes.

---

## 9. QR & Template Files

`print-templates/` folder contains **alignment references**.

They are used by developer to:

* Calculate text positions
* Match real paper coordinates

They are NOT printed during normal operation.

---

## 10. Printing Mechanism

Library used:

```
html2pdf.js
```

Process:

1. Form values captured
2. Injected into print layout container
3. Container converted to PDF canvas
4. Browser print command executed
5. Paper receives overlay text

---

## 11. How to Run Locally

### Method 1 (Simplest)

Just double‑click:

```
index.html
```

Works offline.


## 12. Deployment (Office PC Setup)

Recommended setup:

* One dedicated booking counter PC
* Connected laser printer
* Custom paper tray loaded with LR slips
* Browser set to EDGE
* Zoom level fixed 100%

Important:
Never change browser zoom or Windows display scaling.

---

## 13. Customization Guide

To change company details:
Edit:

```
index.html → header section
```

To change print alignment:
Edit CSS absolute positions inside each LR page.

Example:

```
.top-left { left: 120px; top: 84px; }
```

Move values pixel by pixel until matching paper boxes.

---

## 14. Known Limitations

* Database access details intentionally excluded from public repository
* No report history
* No LR search
* No user login
* Depends on fixed printer
* Screen resolution sensitive

This system is designed as **counter printing tool**, not ERP.

---

## 15. Recommended Future Improvements

* LR number auto generation
* Daily booking report
* GST billing export
* Branch networking
* Thermal printer support
* PDF archival
* User authentication

---

## 16. Security Notes

Currently:

* Runs locally
* No internet exposure
* No sensitive data transmission

Safe for office internal network usage.

---

## 17. Developer Notes

This project required real‑world calibration.
Every field position was manually aligned with physical paper using test prints.

This type of project is called:

> **Print Overlay Alignment Software**

Very common in transport, couriers, and warehouses in India.

---

## 18. Credits

Client: ARS Atlas Roadways
Project Type: Live Operational Logistics Software
Purpose: LR Entry Automation & Pre‑Printed Slip Printing

---

## 19. License

Private Client Project.
Not intended for public commercial redistribution without permission.

---

### End of Documentation
