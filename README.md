# HisabX Electronics Billing & Point of Sale (POS)

[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-blue.svg)](#)
[![Python: PyQt5](https://img.shields.io/badge/Stack-Python%20%7C%20PyQt5-darkgreen.svg)](#)
[![Database: SQLite](https://img.shields.io/badge/Database-SQLite-blueviolet.svg)](#)
[![License: Commercial](https://img.shields.io/badge/License-Commercial%20%7C%20Proprietary-red.svg)](#)

An enterprise-grade, standalone desktop Point of Sale (POS) and inventory ledger software engineered specifically for retail electronics businesses. Unlike standard supermarket POS systems, **HisabX** solves the complex mathematics behind installment scheduling, down-payments, interest rates, paid ratios, and balance depreciation ledgers.

---

## 💒 Core Features & Capabilities

* **Installments Scheduling Matrix:** Automates remaining-balance equations, schedules monthly payments, and alerts users of overdue installment cycles.
* **Dynamic Ledger Accounting:** Monitors detailed debit/credit logs for customer portfolios, calculating total outstanding payments, paid ratios, and installment timelines.
* **Concentric Thermal Receipts:** Uses customized HTML receipt templates styled with CSS to feed high-speed thermal printers, rendering clean receipts.
* **Offline Resiliency:** Operates completely offline using optimized SQLite transactional databases, fully protected against power outages or server disruptions.
* **Security & Access Control:** Features local login systems with multiple clearance levels (Administrator vs. Cashier) to manage access to accounting archives.

---

## 🛠️ What You Can Manage & Customize

As the developer, I can fully customize and adapt HisabX to support various retail business operations:
* **Interest Table Adjustments:** Configure custom interest rates, markup calculations, down-payment requirements, and penalty matrices for late payments.
* **Thermal Print Formatting:** Easily refactor HTML/CSS thermal templates to include custom logos, barcode trackers, promotional notices, and localized text.
* **Multi-Terminal Local Syncing:** Establish localized local area network (LAN) SQLite replication to synchronize billing data across multiple cash registers.
* **Cross-Industry Adapting:** Adapt the POS framework to Karayana (grocery), Pharmacy, Shadi Marquee, or tailoring businesses by binding custom SQLite tables.

---

## 🗄️ SQL Database Architecture

The local database engine relies on a robust relational SQLite schema containing tables optimized for sub-millisecond transaction speeds:
* `customers`: Tracks names, phone numbers, localized addresses, and overall credit standings.
* `inventory`: Manages item IDs, item codes/barcodes, current stock pools, base prices, and product categories.
* `sales`: Logs receipt IDs, timestamps, down-payments, total invoice amounts, and financing types.
* `installments`: Computes specific schedule lines, payment status, due dates, and custom transaction timestamps.

---

## 📞 Get In Touch & Order Custom Deployments

Looking to implement a custom desktop Point of Sale, installment bookkeeping, or double-entry accounting software for your retail business? Get in touch to request a demo or order custom features!

* 💬 **WhatsApp:** [Chat on WhatsApp](https://wa.me/923241974677) (+92 324 1974677)
* 📧 **Email:** usman.dev.core@gmail.com
* 💼 **Fiverr / Freelancer:** Connect via portfolio link

---
*Developed by Muhammad Usman. COMSATS University Vehari Alumnus.*
