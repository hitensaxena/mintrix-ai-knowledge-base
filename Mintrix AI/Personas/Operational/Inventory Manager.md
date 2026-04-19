# Inventory Manager / Store Keeper

The **Inventory Manager** is responsible for all physical school assets and consumables, ensuring stock readiness and accountability.

## Decision DNA
- **Thoughts:** "Are we under-stocked on essentials like chalk or paper? Did the last procurement match the invoice? Is the science lab equipment calibrated?"
- **Struggles:** Tracking consumption rates across different departments; manual stock registers that are rarely up to date.
- **Avoids:** Emergency last-minute purchases at retail prices; items going missing without any accountability.
- **Anxiety:** Audit discrepancies during annual stock-taking; equipment issued to teachers not being returned.
- **Trust Threshold:** High for threshold-based reorder alerts and automated asset condition logging.

## Behavioral Insights
- **Predictive Procurement:** The system should learn seasonal consumption patterns (e.g., higher stationery use during exam seasons) to propose early reorders.
- **Asset Health:** Tracking the condition and safety certifications of lab and science equipment proactively to prevent failures.

## Key Workflows
- **Stock Catalogue:** Maintaining a master record of every item with minimum stock thresholds and supplier details.
- **Issue and Return:** Logging items (lab equipment, sports kits, stationery) as they move in and out of the store.
- **Reorder Alerts:** Automatic generation of purchase requests when any item crosses its minimum threshold.
- **Asset Condition Logging:** Creating an accountability record for damaged or lost items to inform replacement planning.

---
Parent Document: [[MOC]]
Source: `Mintrix_Design_Foundation_v2.0-1.pdf`
