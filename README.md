# Simphony Tablet POS

A Flutter app for Android tablets to take restaurant orders on Oracle Simphony Gen2, through a web dashboard.

## What it does
- PIN login and revenue center selection
- Menu, combos, discounts and tenders
- Open checks and check closing
- Room charge through Oracle OPERA
- Each tablet must be approved before use
- Order sync status on screen

## Overview
```mermaid
flowchart LR
  T[Tablet app] --> D[Web dashboard] --> S[Simphony Gen2]
```

## How it works

```mermaid
sequenceDiagram
  actor W as Waiter
  participant T as Tablet app
  participant D as Dashboard API
  T->>D: Check device license
  W->>T: PIN login and choose revenue center
  T->>D: Load menu, tenders and discounts
  W->>T: Add items and condiments
  T->>D: Submit order
  D-->>T: Order status
  W->>T: Close check or charge to room
```

## What is inside

| Module | Responsibility |
| :--- | :--- |
| Screens | Login, ordering, cart, condiment selection, configuration |
| Services | Menu, checks, tenders, discounts, in house guests |
| Device | Device identity, lock mode, admin PIN and secure storage |
| Order safety | Unique request keys and a guard against double submit |

## Engineering details

- Responsive menu grid for different tablet sizes
- Tablet is logged out when its license is revoked
- Supports older Android versions

**Stack:** Flutter, Dart

---

## 🔒 Source code

The **full source code of this project exists and is kept in a private repository**. This page is the public overview. I can show the code and a live demo during an interview.
