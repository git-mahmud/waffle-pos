<div align="center">

# Waffle POS

**A lightweight point-of-sale system for small waffle shops**

Orders, stock, expenses and daily profit in one HTML file. No server, no install, no monthly fee.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

</div>

![Waffle POS order screen](screenshot.png)

---

## Overview

Waffle POS helps a shop owner answer one question at the end of each day: **how much did I really earn?**
It records every sale, deducts ingredients from stock, and calculates net profit after food cost, fees, expenses, wastage and fixed costs.

## Features

| Module | What it does |
|---|---|
| **POS** | Take orders with toppings and discounts. Accepts cash, bKash/Nagad or split payment |
| **Delivery** | Separate price markup and commission for Foodpanda and Pathao |
| **Queue** | Track active orders, waiting time, and ready or completed status |
| **Stock** | Deducts ingredients by recipe and warns when stock is low |
| **Expenses** | Records shop expenses separately from owner withdrawals |
| **Closing** | Cash drawer check, wastage, net profit, break-even and payback progress |
| **Setup** | Edit menu prices, recipes and costs. Back up and restore data |

## Getting started

```bash
git clone https://github.com/git-mahmud/waffle-pos.git
cd waffle-pos
```

Open `index.html` in any modern browser.

## Daily workflow

1. **Before opening:** check stock and set the opening cash.
2. **During the day:** take orders in **POS** and update them in **Queue**.
3. **Spending money:** record it in **Expense**.
4. **At closing:** add wastage, count the cash and save the closing.
5. **After closing:** download a backup from **Setup**.

## Profit calculation

```
Net sales    = Gross sales − Discounts − App commission
Gross profit = Net sales − Mobile payment fees − Food cost
Net profit   = Gross profit − Daily expenses − Wastage − Daily fixed cost
```

## Data and privacy

All data is stored in the browser's `localStorage` on your device. Nothing is sent to a server.

> **Important:** Clearing browser data deletes your records. Download backups regularly.

## Roadmap

- [ ] Sales reports by week and month
- [ ] Printable receipts
- [ ] Sync between devices

## Author

**Mahmud** · [@git-mahmud](https://github.com/git-mahmud)
