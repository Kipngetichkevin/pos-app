# 🛒 Duka POS – Point of Sale & Stock Management for Kenyan Shops

A full **point-of-sale and inventory system** built with **Laravel 13 (PHP 8.3)** for dukas, mini-marts and multi-branch retail shops in Kenya – with **M-Pesa** payments and **KRA eTIMS** support built in.

![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![M-Pesa](https://img.shields.io/badge/M--Pesa-C2B%20%2F%20STK-4CAF50)
![KRA eTIMS](https://img.shields.io/badge/KRA-eTIMS-0D47A1)
![Status](https://img.shields.io/badge/status-active%20development-orange)

---

## ✨ Features

### 🧾 Selling
- Fast **POS screen** with product search and **barcode lookup**
- **Shifts and tills** – open a shift, sell, and close with totals per cashier
- **Split payments** per sale (cash, M-Pesa and more)
- **Receipts** and **sale returns** linked to the original sale and shift
- **Customers** with account transactions and **price levels** (e.g. retail vs wholesale)

### 📦 Stock & purchasing
- Products with **categories, units, pack sizes and repacking** (sell by piece, pack or carton)
- **Stock batches, stock levels and a full stock-movement history**
- **Suppliers and goods-received notes** for incoming stock
- **Stock takes** (physical counts) and **stock transfers between branches**

### 💰 Money & compliance
- **M-Pesa integration** – C2B transactions captured and matched to sales and expenses
- **Expenses** tracking, including M-Pesa-paid expenses
- **Tax rates** and **KRA eTIMS** tables for electronic tax invoicing
- **Reports** and a **dashboard** for daily sales and stock position

### 🔐 Control
- **Multi-branch** set-up with users assigned to branches
- **User management** and login
- **Audit log** of sensitive actions
- **Sync tables** to support data synchronisation

---

## 🗂️ Main modules

`Dashboard` · `POS` · `Shifts` · `Receipts` · `Returns` · `Customers` · `Products` · `Stock` · `Stock Takes` · `Transfers` · `Goods Receiving` · `Sales` · `Expenses` · `Reports` · `Audit` · `eTIMS` · `Users`

---

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| Backend | Laravel 13, PHP 8.3 |
| Views | Laravel Blade |
| Database | MySQL (any Laravel-supported database) |
| Payments | Safaricom M-Pesa (Daraja API) |
| Tax | KRA eTIMS |

---

## 🚀 Getting started

```bash
git clone https://github.com/Kipngetichkevin/pos-app.git
cd pos-app
composer install
cp .env.example .env
php artisan key:generate
# set your DB_* values in .env, then:
php artisan migrate
php artisan serve
```

Then open `http://localhost:8000` and log in.

> For M-Pesa and eTIMS, add your own sandbox/production credentials to `.env`.

---

## 📸 Screenshots

_Coming soon – POS screen, dashboard, stock and reports._

---

## 👤 Author

**Kevin Kipngetich** – ICT Officer & Laravel developer, Nairobi  
📧 kipngetichkevin97@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/kipngetich-kevin-b22026172) · 🐙 [GitHub](https://github.com/Kipngetichkevin)
