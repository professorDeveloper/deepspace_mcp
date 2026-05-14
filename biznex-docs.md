# 📚 Biznex Cloud — To'liq Hujjatlar / Complete Documentation

> **Biznex Cloud** — restoran va umumiy ovqatlanish korxonalari uchun korporativ boshqaruv tizimi.  
> Ushbu hujjat barcha modullar va bo'limlarning to'liq mazmunini o'z ichiga oladi.

---

## 📑 Mundarija / Table of Contents

1. [Kirish / Introduction](#1-kirish--introduction)
2. [Boshlash / Getting Started](#2-boshlash--getting-started)
   - [2.1 Ro'yxatdan o'tish / Registration & Login](#21-royxatdan-otish--registration--login)
   - [2.2 Tashkilot yaratish / Organization Setup](#22-tashkilot-yaratish--organization-setup)
   - [2.3 Filial sozlash / Branch Configuration](#23-filial-sozlash--branch-configuration)
   - [2.4 Xodimlarni qo'shish / Staff Onboarding](#24-xodimlarni-qoshish--staff-onboarding)
3. [Back Office](#3-back-office)
   - [3.1 Dashboard / Bosh sahifa](#31-dashboard--bosh-sahifa)
   - [3.2 Menyu boshqaruvi / Menu & Catalog](#32-menyu-boshqaruvi--menu--catalog)
   - [3.3 Modifierlar va Variantlar](#33-modifierlar-va-variantlar--modifiers--variants)
   - [3.4 Ingredientlar / Ingredients](#34-ingredientlar--ingredients)
   - [3.5 Retseptlar / Recipes & Tech Cards](#35-retseptlar--recipes--tech-cards)
   - [3.6 Buyurtmalar / Orders Management](#36-buyurtmalar--orders-management)
   - [3.7 Ishlab chiqarish aktlari / Production Acts](#37-ishlab-chiqarish-aktlari--production-acts)
   - [3.8 Chiqindilar / Waste Tracking](#38-chiqindilar--waste-tracking)
   - [3.9 Inventarizatsiya / Inventory Audit](#39-inventarizatsiya--inventory-audit)
   - [3.10 Filiallar arasi o'tkazma / Inter-Branch Transfer](#310-filiallar-arasi-otkazma--inter-branch-transfer)
   - [3.11 Qoldiq jurnali / Stock Logs](#311-qoldiq-jurnali--stock-logs)
   - [3.12 Yetkazib beruvchilar / Suppliers & Purchase Orders](#312-yetkazib-beruvchilar--suppliers--purchase-orders)
   - [3.13 Zallar va Stollar / Tables, Halls & Reservations](#313-zallar-va-stollar--tables-halls--reservations)
   - [3.14 Xodimlar va Smenalar / Staff & Shifts](#314-xodimlar-va-smenalar--staff--shifts)
   - [3.15 Moliya va Kassa seanslari / Finance & Sessions](#315-moliya-va-kassa-seanslari--finance--sessions)
   - [3.16 Sozlamalar / Settings](#316-sozlamalar--settings)
   - [3.17 Oshxona / Kitchen Management](#317-oshxona--kitchen-management)
   - [3.18 Mijozlar / Customer Management & CRM](#318-mijozlar--customer-management--crm)
   - [3.19 Rezervatsiyalar / Reservations](#319-rezervatsiyalar--reservations)
   - [3.20 Analitika / Analytics & BI](#320-analitika--analytics--bi)
   - [3.21 Qaytarish va Almashtirish / Returns, Refunds & Exchange](#321-qaytarish-va-almashtirish--returns-refunds--exchange)
   - [3.22 Rollar va Ruxsatlar / Roles & Permissions](#322-rollar-va-ruxsatlar--roles--permissions)
   - [3.23 Kombo Yaratuvchi / Combo Builder](#323-kombo-yaratuvchi--combo-builder)
   - [3.24 Integratsiyalar / Integrations Marketplace](#324-integratsiyalar--integrations-marketplace)
   - [3.25 X-Hisobot / X-Report (Oraliq Hisobot)](#325-x-hisobot--x-report-oraliq-hisobot)
   - [3.26 Naqd Kirim va Chiqim / Cash In & Cash Out](#326-naqd-kirim-va-chiqim--cash-in--cash-out)
   - [3.27 To'lov Tarixi / Payment History](#327-tolov-tarixi--payment-history)
   - [3.28 Delivery Kuzatuv / Delivery Tracking Board](#328-delivery-kuzatuv--delivery-tracking-board)
   - [3.29 Oshxona Chiptalari va Chek Chop Etish / Kitchen Ticket & Receipt Print](#329-oshxona-chiptalari-va-chek-chop-etish--kitchen-ticket--receipt-print)
4. [POS Terminal](#4-pos-terminal)
   - [4.1 Kirish va PIN / Login & PIN Auth](#41-kirish-va-pin--login--pin-auth)
   - [4.2 Smena ochish / Opening a Shift](#42-smena-ochish--opening-a-shift)
   - [4.3 Buyurtma yaratish / Creating Orders](#43-buyurtma-yaratish--creating-orders)
   - [4.4 To'lov qabul qilish / Processing Payments](#44-tolov-qabul-qilish--processing-payments)
   - [4.5 Smena yopish / Closing Shift & Z-Report](#45-smena-yopish--closing-shift--z-report)
   - [4.6 Rezervatsiyalar (POS)](#46-rezervatsiyalar-pos)
   - [4.7 Menejer Tasdiqi / Manager Approval PIN](#47-menejer-tasdiqi--manager-approval-pin)
5. [Kitchen Display System (KDS)](#5-kitchen-display-system-kds)
   - [5.1 KDS Overview & Login](#51-kds-overview--login)
   - [5.2 Buyurtmalar / Managing Kitchen Orders](#52-buyurtmalar--managing-kitchen-orders)
   - [5.3 Stansiyalar / Stations & Routing](#53-stansiyalar--stations--routing)
   - [5.4 Expediter Ko'rinishi / Expediter View](#54-expediter-korinishi--expediter-view)
   - [5.5 All Day Summary va 86-qilish](#55-all-day-summary-va-86-qilish)
6. [Kiosk & Online Menu](#6-kiosk--online-menu)
   - [6.1 Self-Service Kiosk](#61-self-service-kiosk)
   - [6.2 Online Menu](#62-online-menu)
   - [6.3 Kiosk — Loyallik Ekrani / Loyalty Screen](#63-kiosk--loyallik-ekrani--loyalty-screen)
   - [6.4 Online Menu — Jonli Buyurtma / Live Order Status](#64-online-menu--jonli-buyurtma--live-order-status)
   - [6.5 Online Menu — Hisob-kitob / Bill Screen](#65-online-menu--hisob-kitob--bill-screen)
   - [6.6 Online Menu — Sharh Qoldirish / Review Screen](#66-online-menu--sharh-qoldirish--review-screen)
7. [Head Office Panel](#7-head-office-panel)
   - [7.1 Head Office Dashboard](#71-head-office-dashboard)
   - [7.2 Tashkilot profili / Organization Profile](#72-tashkilot-profili--organization-profile)
   - [7.3 Filiallar / Branches Management](#73-filiallar--branches-management)
   - [7.4 Moliya / Finance Overview](#74-moliya--finance-overview)
   - [7.5 Analitika / Analytics & BI](#75-analitika--analytics--bi)
   - [7.6 Korporativ Xodimlar / Corporate Staff](#76-korporativ-xodimlar--corporate-staff)
   - [7.7 Korporativ Menyu / Corporate Menu](#77-korporativ-menyu--corporate-menu)
   - [7.8 Markaziy Ombor / Central Inventory](#78-markaziy-ombor--central-inventory)
   - [7.9 Korporativ Chegirmalar / Corporate Discounts](#79-korporativ-chegirmalar--corporate-discounts)
   - [7.10 Korporativ Moliya / Corporate Finance](#710-korporativ-moliya--corporate-finance)
   - [7.11 Filiallar arasi Xodim Almashishi / Borrowed Employee System](#711-filiallar-arasi-xodim-almashishi--borrowed-employee-system)
   - [7.12 Filiallar Taqqoslash / Branch Comparison](#712-filiallar-taqqoslash--branch-comparison)
   - [7.13 Byudjet Rejalashtirish / Budget Planning](#713-byudjet-rejalashtirish--budget-planning)
   - [7.14 Moliyaviy Prognozlar / Financial Projections](#714-moliyaviy-prognozlar--financial-projections)
   - [7.15 Markaziy Oshxona / Central Kitchen](#715-markaziy-oshxona--central-kitchen)
   - [7.16 Kanal Menyu Boshqaruvi / Channel Menu Management](#716-kanal-menyu-boshqaruvi--channel-menu-management)
   - [7.17 Xarajat Markazlari / Cost Center Management](#717-xarajat-markazlari--cost-center-management)
   - [7.18 Mijozlar Mukofotlar Omborlari / Customer Rewards Vault](#718-mijozlar-mukofotlar-omborlari--customer-rewards-vault)
   - [7.19 Yetkazib Berish Floti / Delivery Fleet Management](#719-yetkazib-berish-floti--delivery-fleet-management)
   - [7.20 Talab Prognozlash / Demand Forecasting](#720-talab-prognozlash--demand-forecasting)
   - [7.21 Xodimlar Gamifikatsiyasi / Employee Gamification](#721-xodimlar-gamifikatsiyasi--employee-gamification)
   - [7.22 Xodimlar O'qitish / Employee Training](#722-xodimlar-oqitish--employee-training)
   - [7.23 Ish Faoliyati Bahosi / Performance Review](#723-ish-faoliyati-bahosi--performance-review)
   - [7.24 Firibgarlikni Aniqlash / Fraud Detection](#724-firibgarlikni-aniqlash--fraud-detection)
   - [7.25 Qurilmalar Monitoringi / Hardware Management](#725-qurilmalar-monitoringi--hardware-management)
   - [7.26 Loyallik Dasturi / Loyalty Program Management](#726-loyallik-dasturi--loyalty-program-management)
   - [7.27 Marketing Kampaniyalar / Marketing Campaign Manager](#727-marketing-kampaniyalar--marketing-campaign-manager)
   - [7.28 Mobil Ilova Boshqaruvi / Mobile App Management](#728-mobil-ilova-boshqaruvi--mobile-app-management)
   - [7.29 Bildirishnomalar Markazi / Notification Center](#729-bildirishnomalar-markazi--notification-center)
   - [7.30 Ish Haqi Boshqaruvi / Payroll Management](#730-ish-haqi-boshqaruvi--payroll-management)
   - [7.31 Xarid Buyurtmalari Tizimi / Purchase Order System](#731-xarid-buyurtmalari-tizimi--purchase-order-system)
   - [7.32 Sifat Nazorati / Quality Control](#732-sifat-nazorati--quality-control)
   - [7.33 Real Vaqt Operatsiyalari / Real-Time Operations Dashboard](#733-real-vaqt-operatsiyalari--real-time-operations-dashboard)
   - [7.34 Mintaqaviy Narxlash / Regional Pricing](#734-mintaqaviy-narxlash--regional-pricing)
   - [7.35 Sotuv Maqsadlari / Sales Target Management](#735-sotuv-maqsadlari--sales-target-management)
   - [7.36 Ombor Boshqaruvi / Warehouse Management](#736-ombor-boshqaruvi--warehouse-management)
   - [7.37 Head Office Sozlamalari / Branch Settings](#737-head-office-sozlamalari--branch-settings)
8. [Admin Panel](#8-admin-panel)
   - [8.1 Dashboard — Admin Panel](#81-dashboard--admin-panel)
   - [8.2 Mijozlar / Clients Management](#82-mijozlar--clients-management)
   - [8.3 Obuna rejalari / Plans & Pricing](#83-obuna-rejalari--plans--pricing)
   - [8.4 Qurilmalar ijarasi / Device Rental Management](#84-qurilmalar-ijarasi--device-rental-management)
   - [8.5 Qurilmalar ombori / Devices Warehouse](#85-qurilmalar-ombori--devices-warehouse)
   - [8.6 Xodimlar / Employees Management](#86-xodimlar--employees-management)
   - [8.7 Tech Support Management](#87-tech-support-management)
   - [8.8 Marketing Management](#88-marketing-management)
   - [8.9 Analitika / Platform Analytics](#89-analitika--platform-analytics)
   - [8.10 Kengaytirilgan Analitika / Enhanced Analytics Dashboard](#810-kengaytirilgan-analitika--enhanced-analytics-dashboard)
   - [8.11 Lid Qo'shish / Add Lead (CRM Pipeline)](#811-lid-qoshish--add-lead-crm-pipeline)
   - [8.12 Xodim Profil Sozlamalari / Employee Profile Settings](#812-xodim-profil-sozlamalari--employee-profile-settings)
   - [8.13 Mijoz Amallari Modali / Client Actions Modal](#813-mijoz-amallari-modali--client-actions-modal)
9. [Playwright MCP Qo'llanma](#9-playwright-mcp-qollanma)
   - [9.1 Fayl va papka tuzilmasi](#91-fayl-va-papka-tuzilmasi)
   - [9.2 Screenshot olish workflow](#92-screenshot-olish-workflow)
   - [9.3 Playwright MCP sozlash](#93-playwright-mcp-sozlash)

---

## 1. Kirish / Introduction

# 🔖 Kirish / Introduction

## Biznex Cloud haqida / About Biznex Cloud

**Biznex Cloud** — restoran va umumiy ovqatlanish korxonalari uchun mo'ljallangan korporativ boshqaruv tizimi. Tizim quyidagi asosiy muammolarni hal qiladi:

- **Fragmentatsiya** — kassa, inventar, moliya va xodimlar boshqaruvi alohida tizimlarda
- **Ko'ruvchilik yo'qligi** — real-time savdo va inventar ko'rsatkichlari yo'q
- **Korporativ nazorat** — bir nechta filialni yagona paneldan boshqarish imkoni yo'q

Biznex Cloud bu muammolarni yagona platforma orqali hal qiladi: **POS Terminal → KDS → Back Office → Head Office → Admin Panel**.

## Platforma arxitekturasi / Platform Architecture

| Komponent | Texnologiya |
|-----------|-------------|
| Backend | Java 25 + Spring Boot 4 |
| Frontend | React 19 |
| Autentifikatsiya | Keycloak 26.4 |
| Ma'lumotlar bazasi | PostgreSQL 17 |
| Kesh | Redis 7 |

## Asosiy modullar / Key Modules

| Modul | Maqsad | Foydalanuvchi |
|-------|--------|---------------|
| **POS Terminal** | Buyurtma qabul qilish va to'lov | Kassir, Ofitsant |
| **KDS** | Oshxona buyurtma ekrani | Oshpaz |
| **Back Office** | Filial boshqaruvi | Filial menejeri |
| **Head Office** | Korporativ nazorat | Biznes egasi |
| **Admin Panel** | Platforma boshqaruvi | Biznex jamoasi |
| **Kiosk** | O'z-o'ziga xizmat | Mijozlar |
| **Online Menu** | QR menyu | Mijozlar |

## Foydalanuvchi rollari / User Roles

| Rol | Daraja | Kirish |
|-----|--------|--------|
| `PLATFORM_ADMIN` | Platforma | Barcha modullar |
| `CLIENT_OWNER` | Korporativ | Head Office + Back Office (barcha filiallar) |
| `BRANCH_MANAGER` | Filial | Back Office (o'z filiali) |
| `CASHIER` | Filial | POS Terminal |
| `WAITER` | Filial | POS Terminal (cheklangan) |
| `COOK` | Filial | KDS |

## Tizim URL'lari / System URLs

| Panel | URL |
|-------|-----|
| Back Office | `https://dev.core.biznex.uz/back-office` |
| Head Office | `https://dev.core.biznex.uz/head-office` |
| Admin Panel | `https://dev.core.biznex.uz/admin` |
| POS Terminal | `https://dev.core.biznex.uz/pos` |
| KDS | `https://dev.core.biznex.uz/kds` |
| Kiosk | `https://dev.core.biznex.uz/kiosk` |
| Online Menu | `https://dev.core.biznex.uz/menu/` |

## Test hisob ma'lumotlari / Test Credentials

| Maydon | Qiymat |
|--------|--------|
| Email | `admin@platform.uz` |
| Parol | `admin123` |
| Rol | `PLATFORM_ADMIN` |

> ⚠️ Bu ma'lumotlar faqat test muhiti uchun. Production'da ishlatmang.

## Lug'at / Glossary

| Atama | Izoh |
|-------|------|
| Smena (Shift) | Kassir ish boshlagan vaqtdan yopilgungacha bo'lgan davr |
| Z-hisobot | Smena yopilganda chiqariladigan yakuniy moliyaviy hisobot |
| X-hisobot | Smena yopilmasdan chiqariladigan oraliq hisobot |
| Retsept (Tech Card) | Mahsulot tayyorlash uchun sarflanadigan ingredientlar normasi |
| Stok | Omborxonadagi mavjud ingredient qoldig'i |
| PO (Purchase Order) | Yetkazib beruvchiga yuborilgan rasmiy xarid buyurtmasi |
| KDS | Kitchen Display System — Oshxona ekrani |
| Routing | Buyurtma elementlarini qaysi KDS stansiyasiga yuborish qoidasi |
| Modifier | Mahsulotga qo'shiladigan qo'shimcha tanlov |
| Variant | Bir mahsulotning turli ko'rinishlari |
| RBAC | Role-Based Access Control — rol asosidagi ruxsat tizimi |

---

## 2. Boshlash / Getting Started

**Bo'limlar:**
1. Ro'yxatdan o'tish / Registration & Login
2. Tashkilot yaratish / Organization Setup
3. Filial sozlash / Branch Configuration
4. Xodimlarni qo'shish / Staff Onboarding

---

### 2.1 Ro'yxatdan o'tish / Registration & Login

## Login jarayoni / Login Flow

1. `https://dev.core.biznex.uz/` manziliga o'ting
2. **Keycloak** login sahifasi ochiladi
3. Email va parolni kiriting
4. **Kirish** tugmasini bosing — Hub sahifasiga yo'naltirilasiz

## Hub sahifasi / Hub Page

Muvaffaqiyatli kirishdan keyin Hub sahifasi ko'rsatiladi. Sizning rolingizga qarab quyidagi panellarga kirish mumkin:

| Rol | Mavjud panellar |
|-----|-----------------|
| PLATFORM_ADMIN | Admin Panel, Head Office, Back Office (istalgan filial), POS, KDS |
| CLIENT_OWNER | Head Office, Back Office (barcha filiallar), POS, KDS |
| BRANCH_MANAGER | Back Office (o'z filiali), POS, KDS |
| CASHIER / WAITER | POS Terminal |
| COOK | KDS |

## Mijoz ro'yxatga olish / Client Registration

Yangi restoran mijozini ro'yxatga olish faqat `PLATFORM_ADMIN` tomonidan amalga oshiriladi:

1. Admin Panel → Clients → **"+ Add New Client"**
2. Mijoz ma'lumotlari: ism, tashkilot, obuna rejasi, email
3. Tizim avtomatik parol yaratadi va email orqali yuboradi
4. Mijoz birinchi kirishda parolni o'zgartiradi

## Parolni tiklash / Password Reset

1. Login sahifasida **"Parolni unutdingizmi?"** havolasini bosing
2. Email manzilingizni kiriting
3. Emaildagi havolaga bosing
4. Yangi parol o'rnating

## Keycloak konfiguratsiyasi

| Parametr | Qiymat |
|----------|--------|
| Realm | `biznex-cloud` |
| Client | `biznex-frontend-bff` |
| Auth flow | Authorization Code + PKCE |
| Session | 8 soat (sozlanadi) |

---

### 2.2 Tashkilot yaratish / Organization Setup

## Tashkilot nima? / What is Organization?

**Tashkilot (Organization)** — Biznex tizimidagi eng yuqori darajali birlik. Bitta tashkilotga bir nechta filial tegishli bo'ladi. Tashkilot profili Head Office'da boshqariladi.

## Tashkilot profili maydonlari / Organization Profile Fields

**Asosiy ma'lumotlar:**

| Maydon | Majburiy | Tavsif |
|--------|----------|--------|
| Tashkilot nomi | ✅ | Ekranda ko'rinadigan nom |
| Yuridik nom | ✅ | Rasmiy kompaniya nomi |
| Logotip | ⬜ | JPG/PNG, max 2MB |
| Tavsif | ⬜ | Qisqa tavsif |

**Aloqa ma'lumotlari:**

| Maydon | Tavsif |
|--------|--------|
| Telefon | Asosiy raqam |
| Email | Korporativ email |
| Veb-sayt | Kompaniya sayti URL |
| Manzil | Bosh ofis manzili |

**Yuridik ma'lumotlar:**

| Maydon | Tavsif |
|--------|--------|
| INN/STIR | Soliq identifikatsiya raqami |
| Bank hisobi | Asosiy hisob raqami |
| Bank nomi | Xizmat ko'rsatuvchi bank |

## Obuna holati / Subscription Status

| Ko'rsatkich | Tavsif |
|-------------|--------|
| Joriy reja | Starter / Professional / Enterprise |
| Amal qilish muddati | Qachon tugaydi |
| Faol filiallar | Hozir / Reja limiti |
| Foydalanuvchilar | Hozir / Reja limiti |

## Birinchi qo'yilish / First-time Setup Checklist

1. ✅ Tashkilot profili to'ldirildi
2. ✅ Logotip yuklandi
3. ✅ Birinchi filial yaratildi
4. ✅ BRANCH_MANAGER tayinlandi
5. ✅ Menyu kategoriyalari yaratildi
6. ✅ Mahsulotlar qo'shildi
7. ✅ Ingredientlar kiritildi
8. ✅ Retseptlar bog'landi
9. ✅ Kassir/Ofitsant qo'shildi
10. ✅ POS Terminal test qilindi

---

### 2.3 Filial sozlash / Branch Configuration

## Filial nima? / What is Branch?

**Filial (Branch)** — bitta jismoniy joylashuv (restoran, kafe, filial). Har bir filial o'z Back Office'iga, o'z xodimlari, menyu va inventariga ega.

## Yangi filial yaratish / Creating a Branch

1. Head Office → Filiallar → **"Yangi filial / New Branch"** tugmasini bosing
2. To'ldiring:

| Maydon | Majburiy |
|--------|----------|
| Filial nomi | ✅ |
| Manzil | ✅ |
| Telefon | ✅ |
| BRANCH_MANAGER (email) | ✅ |
| Valyuta | ✅ (standart: UZS) |
| Ish vaqti | ⬜ |

3. **Saqlash / Save**
4. Tizim BRANCH_MANAGER uchun hisob yaratadi va email yuboradi

## Filial sozlamalari / Branch Settings (8 tab)

| Tab | Tavsif |
|-----|--------|
| **General** | Nom, manzil, til, valyuta, ish vaqti |
| **Payment** | To'lov usullari (Naqd, Karta, Payme, Click, Bank) |
| **Tax** | Soliq turi, OFD, INN |
| **Orders** | Buyurtma turlari, avto-tasdiqlash |
| **Delivery** | Yetkazib berish zonasi, narx, vaqt |
| **Printing** | Printer turi, chek eni (58/80mm) |
| **Notifications** | Email bildirishnomalar |
| **Security** | PIN uzunligi, bloklash, sessiya muddati |

---

### 2.4 Xodimlarni qo'shish / Staff Onboarding

## Xodim qo'shish / Adding Employee

1. Back Office → Xodimlar → **"+ Add Employee"** tugmasini bosing
2. To'ldiring:

| Maydon | Majburiy | Cheklov |
|--------|----------|---------|
| Ism | ✅ | Min 2, max 50 belgi |
| Familiya | ✅ | Min 2, max 50 belgi |
| Telefon | ✅ | +998XXXXXXXXX formati |
| Rol | ✅ | CASHIER / COOK / WAITER / BRANCH_MANAGER |
| PIN | ✅ | 4 yoki 6 raqam |
| Email | ⬜ | |
| Maosh | ⬜ | |

3. **Saqlash** — yangi PIN ekranda ko'rsatiladi (bir marta)

## Rollar va ruxsatlar / Role Access Matrix

| Rol | POS | Back Office | KDS |
|-----|-----|-------------|-----|
| BRANCH_MANAGER | ✅ | ✅ To'liq | ✅ |
| CASHIER | ✅ | ❌ | ❌ |
| WAITER | ✅ Cheklangan | ❌ | ❌ |
| COOK | ❌ | ❌ | ✅ |

## Ommaviy import / Bulk Import

Excel yoki CSV faylidan xodimlarni import qilish:
1. Xodimlar → **"Import"** tugmasini bosing
2. Shablon faylni yuklab oling
3. To'ldiring va yuklang
4. Xatolar ro'yxati ko'rsatiladi

---

## 3. Back Office

Back Office — bitta filialning to'liq boshqaruv paneli.

**Kirish URL:** `https://dev.core.biznex.uz/back-office`

**Rollar:**

| Rol | Kirish huquqi |
|-----|---------------|
| BRANCH_MANAGER | To'liq kirish (o'z filiali) |
| CLIENT_OWNER | To'liq kirish (barcha filiallar) |
| PLATFORM_ADMIN | To'liq kirish |
| CASHIER / WAITER | Kirish yo'q |

---

### 3.1 Dashboard / Bosh sahifa

## KPI Kartalar

| Karta | Tavsif |
|-------|--------|
| 💰 Bugungi Daromad | Joriy kun uchun jami tushum (UZS) |
| 📋 Faol Buyurtmalar | Hozir ochiq buyurtmalar soni |
| 🛒 Bugungi Buyurtmalar | Bugun yakunlangan buyurtmalar |
| 🧾 O'rtacha Chek | Jami sotuv ÷ buyurtmalar soni |

## Grafiklar / Charts

| Grafik | Tavsif |
|--------|--------|
| Savdo Trendi (7 kun) | Oxirgi 7 kunlik sotuv dinamikasi |
| Soatlik Savdo | Qaysi soatda ko'p savdo |
| To'lov Usullari | Naqd/Karta/Online taqsimoti |
| Kategoriya Samaradorligi | Har bir kategoriya savdosi |

## Operatsion Vidjetlar

| Vidjет | Tavsif |
|--------|--------|
| Tables Overview | Hozir band/bo'sh stollar |
| Kitchen Queue | KDS'dagi buyurtmalar |
| Active Staff | Hozir smenada ishlaydigan xodimlar |
| Low Stock Alerts | Minimal darajadan past ingredientlar |

> Ma'lumotlar WebSocket orqali real-time yangilanadi.

---

### 3.2 Menyu boshqaruvi / Menu & Catalog

## Sahifa tablar / Tabs

| Tab | Tavsif |
|-----|--------|
| Kategoriyalar | Menyu toifalari |
| Mahsulotlar | Barcha mahsulotlar |
| Qo'shimchalar | Modifier guruhlari |
| Combolar | To'plamlar |
| Reseptlar | Tex kartalar |

## Mahsulot turlari / Product Types

| Tur | Tavsif | POS xatti-harakati |
|-----|--------|--------------------|
| **Simple** | Oddiy mahsulot | Savatga darhol qo'shiladi |
| **Variant** | Bir nechta variant (kichik/o'rta/katta) | Variant tanlash modali |
| **Weighted** | Og'irlik bo'yicha (kg) | Og'irlik kiritish modali |

## Mahsulot qo'shish / Adding a Product

| Maydon | Majburiy | Tavsif |
|--------|----------|--------|
| Nomi (uz) | ✅ | O'zbek tilidagi nom |
| Nomi (ru) | ⬜ | Rus tilidagi nom |
| Kategoriya | ✅ | Qaysi kategoriyaga tegishli |
| Tur | ✅ | Simple / Variant / Weighted |
| Narx | ✅ | UZS (Weighted uchun kg narxi) |
| Rasm | ⬜ | POS rasmli rejimda ko'rsatiladi |
| Mavjudlik | ✅ | Toggle — Stop-list uchun |

## Stop-list boshqaruvi

- Mahsulot toggle'ni o'chirish → POS'da "Mavjud emas" ko'rsatiladi
- Ingredient tugaganda avtomatik stop-list (retsept bog'langan bo'lsa)
- Ommaviy narx yangilash: kategoriya bo'yicha foiz yoki absolut o'zgarish
- Import/Export: Excel formatida

## Ko'p tilli qo'llab-quvvatlash

- Til tanlash: UZ / RU / EN
- Har bir til uchun alohida nom va tavsif
- POS terminal tilga qarab kerakli nomni ko'rsatadi

---

### 3.3 Modifierlar va Variantlar / Modifiers & Variants

## Modifier guruh turlari / Modifier Group Types

| Tur | Ko'rinish | Xatti-harakat |
|-----|-----------|---------------|
| Yagona tanlov | Radio tugmalar | Faqat bitta tanlash |
| Ko'p tanlov | Checkboxlar | Bir nechta, min/max cheklov |

## Modifier guruh yaratish

1. Menyu → Qo'shimchalar → **"+ Guruh qo'shish"**
2. Nom, tur (yagona/ko'p), min/max tanlash sonini kiriting
3. Modifier elementlarini qo'shing: nomi, qo'shimcha narx
4. Mahsulotlarga bog'lang

## POS terminaldagi xatti-harakat

- Majburiy guruhlar avtomatik birinchi variantni tanlaydi
- To'liq kiritilmaguncha "Savatga qo'shish" bloklanadi
- Modifikatorlar chekda alohida ko'rsatiladi

## Variantlar / Variants

- Variantli mahsulot: har bir variant alohida narx va SKU
- Mavjud/mavjud emas holati alohida boshqariladi
- Har bir variant uchun alohida retsept bog'lanishi mumkin

---

### 3.4 Ingredientlar / Ingredients

## Ingredient holat ko'rsatkichlari

| Belgi | Holat | Shart |
|-------|-------|-------|
| 🟢 | Yetarli | Joriy qoldiq > Min qoldiq |
| 🟡 | Kam | Joriy qoldiq ≤ Min qoldiq |
| 🔴 | Tugayapti | Joriy qoldiq ≤ 0 |

## Ingredient qo'shish maydonlari

| Maydon | Tavsif |
|--------|--------|
| Nomi | Ingredient nomi |
| O'lchov birligi | kg, g, l, ml, dona, paket |
| Joriy qoldiq | Hozirgi ombor qoldig'i |
| Min qoldiq | Ogohlantirish chegarasi |
| Narx | 1 birlik xarid narxi |
| Kategoriya | Guruhlashtirish |

## Harakatlar tarixi / Movement History Types

| Tur | Belgi | Tavsif |
|-----|-------|--------|
| PURCHASE | ➕ | Yetkazib beruvchidan xarid |
| SALE | ➖ | Buyurtmadan avtomatik ayirish |
| WRITE_OFF | ➖ | Chiqindi sifatida hisobdan chiqarish |
| TRANSFER_IN | ➕ | Boshqa filialdan qabul |
| TRANSFER_OUT | ➖ | Boshqa filialga jo'natish |
| PRODUCTION_IN | ➕ | Ishlab chiqarish natijasi |
| PRODUCTION_OUT | ➖ | Ishlab chiqarish uchun sarflangan |
| AUDIT_ADJUSTMENT | ➕/➖ | Inventarizatsiya tuzatishi |

## Yo'qotish hisob-kitobi

| Ko'rsatkich | Formula |
|-------------|---------|
| Cold Loss % | Sovuq holda tozalashda yo'qotish |
| Hot Loss % | Issiqlik ishlovidan keyin yo'qotish |
| Yield % | 100 - Cold Loss - Hot Loss |

---

### 3.5 Retseptlar / Recipes & Tech Cards

## Tex karta yaratish / Creating Tech Card

1. Back Office → Retseptlar → **"+ Retsept qo'shish"**
2. Mahsulotni tanlang
3. Ingredientlarni qo'shing:
   - Ingredient, miqdor (1 porsiya uchun), o'lchov birligi
   - Cold Loss % va Hot Loss %
4. **Saqlash**

Buyurtma to'langandan keyin ingredient qoldiqlari avtomatik kamaytiriladi.

## Food Cost hisob-kitobi

```
Food Cost % = (Tannarx ÷ Sotuv narxi) × 100
```

| Rang | Food Cost % | Baholash |
|------|-------------|----------|
| 🟢 Yashil | < 30% | Yaxshi |
| 🟡 Sariq | 30–40% | O'rtacha |
| 🔴 Qizil | > 40% | Yuqori |

---

### 3.6 Buyurtmalar / Orders Management

## Buyurtma holatlari / Order Statuses

| Holat | Tavsif |
|-------|--------|
| PENDING | Yangi buyurtma, oshxona qabul qilmagan |
| PREPARING | Oshxona tayyorlayapti |
| READY | Tayyor, yetkazishga ruxsat |
| DELIVERED | Mijozga yetkazildi |
| CANCELLED | Bekor qilindi |

## Buyurtma tafsiloti

Har bir buyurtmada:
- Mahsulotlar ro'yxati (nomi, miqdori, narxi, modifikatorlar, izoh)
- To'lov tafsiloti (usul, summa, chegirma)
- Holat tarixi (kim, qachon o'zgartirdi)
- Bekor qilish / Qaytarish / Mahsulot almashtirish imkoni

## Ommaviy holat o'zgartirish

Bir nechta buyurtmani tanlab holat o'zgartirish mumkin.

## Bo'lingan to'lov / Split Payment

Bitta buyurtma uchun bir nechta to'lov usuli:
- Naqd + Karta kombinatsiyasi
- Har bir usul uchun summa alohida kiritiladi
- Teng taqsimlash tugmasi mavjud

## Yetkazib berish kuzatuvi

Delivery buyurtmalar uchun alohida tab — kuryer, manzil, vaqt kuzatuvi.

---

### 3.7 Ishlab chiqarish aktlari / Production Acts

## Akt nima? / What is Production Act?

Xom ingredientlardan tayyor yoki yarim tayyor mahsulot tayyorlashni qayd etadi.

**Misol:** 10 litr limonad tayyorlash:
- **Kiruvchi:** Limon 2 kg, Shakar 1 kg, Suv 10 l
- **Chiquvchi:** Limonad 10 l (yangi ingredient sifatida)

## Akt holatlari

| Holat | Tavsif |
|-------|--------|
| DRAFT | Tahrirlash mumkin, ta'sir yo'q |
| CONFIRMED | Tasdiqlandi, inventar yangilandi |
| CANCELLED | Bekor qilindi |

---

### 3.8 Chiqindilar / Waste Tracking

## Chiqindi sabablari / Write-off Reasons

| Sabab | Tavsif |
|-------|--------|
| SPOILAGE | Mahsulot buzildi |
| LOSS | Yo'qolish |
| QUALITY | Sifatsiz |
| OVERPRODUCTION | Ortiqcha ishlab chiqarish |
| BREAKAGE | Sinish / to'kilish |
| OTHER | Boshqa |

## Food Cost ta'siri

```
Chiqindi ta'siri = Chiqindi miqdori × Ingredient narxi
```

Chiqindi hisoboti Finance → Reports'da aks etadi.

---

### 3.9 Inventarizatsiya / Inventory Audit

## Inventarizatsiya nima?

Omborhona qoldig'ini jismoniy hisoblash va tizim ko'rsatkichlari bilan solishtirish jarayoni.

## Audit bosqichlari

1. Back Office → Inventar → **"Inventarizatsiya boshlash"**
2. Tizim qoldig'i **yashiriladi** (xolis hisoblash uchun)
3. Har bir ingredient uchun jismoniy hisoblangan miqdorni kiriting
4. **"Tasdiqlash"** → tizim qoldiqlari avtomatik yangilanadi

## Audit natijalari

| Natija | Shart | Tavsif |
|--------|-------|--------|
| ✅ Mos / Match | Jismoniy = Tizim | Farq yo'q |
| ➕ Ortiqcha / Surplus | Jismoniy > Tizim | Tizim oshiriladi |
| ➖ Taqchillik / Deficit | Jismoniy < Tizim | Tizim kamaytiriladi |

## Taqchillik sabablari

| Sabab | Tavsiya |
|-------|---------|
| Hisobdan chiqarilmagan chiqindi | Waste Tracking kuchaytirish |
| Retsept xatosi | Recipe Tech Card tekshirish |
| O'g'irlik | Kamera va kirish nazorati |
| Hisoblash xatosi | Avvalgi audit va PO tekshirish |
| O'lchov birligidagi farq | O'lchov birliklarini standartlashtirish |

## Qachon o'tkazish kerak

| Holat | Chastota |
|-------|---------|
| Oylik moliya hisoboti oldidan | Oyda bir marta |
| Xodim o'zgarishida | Har doim |
| Katta tafovut sezilib qolganda | Zarur hollarda |

---

### 3.10 Filiallar arasi o'tkazma / Inter-Branch Transfer

## O'tkazma jarayoni

```
1. Yuboruvchi filial → Yangi o'tkazma yaratadi
2. Yuboruvchi → Ro'yxatni to'ldiradi va tasdiqlaydi
3. Yuboruvchi inventaridan ayiriladi (SENT)
4. Qabul qiluvchi filial → Hujjatni ko'radi
5. Qabul qiluvchi → Jismoniy tekshiradi va tasdiqlaydi
6. Qabul qiluvchi inventariga qo'shiladi (RECEIVED)
```

## KPI Kartalar

| Karta | Tavsif |
|-------|--------|
| Kutilayotgan so'rovlar | Tasdiq kutayotgan o'tkazmalar |
| Yo'ldagi yuborishlar | Yuborilgan, hali qabul qilinmagan |
| Bugun qabul qilindi | Bugun qabul qilingan o'tkazmalar |
| Farq bilan | Miqdor farqi aniqlangan o'tkazmalar |

## O'tkazma holatlari

| Holat | Rang | Tavsif |
|-------|------|--------|
| DRAFT | ⬜ Oq | Tahrirlash mumkin |
| SENT | 🟡 Sariq | Jo'natildi, qabul kutilmoqda |
| RECEIVED | 🟢 Yashil | Tasdiqlandi, inventar yangilandi |
| CANCELLED | 🔴 Qizil | Bekor qilindi |

## Farq bilan qabul qilish

Yuborilgan 10 kg, qabul 9 kg bo'lsa:
- Qabul formasi → 9 kg kiriting
- Farq: −1 kg
- Qabul qiluvchi inventariga **faqat 9 kg** qo'shiladi

---

### 3.11 Qoldiq jurnali / Stock Logs

## Jurnal turlari

| Tur | Belgi | Tavsif |
|-----|-------|--------|
| PURCHASE | ➕ | Yetkazib beruvchidan xarid |
| SALE | ➖ | Buyurtmadan avtomatik ayirish |
| WRITE_OFF | ➖ | Chiqindi sifatida hisobdan chiqarish |
| TRANSFER_IN | ➕ | Boshqa filialdan qabul |
| TRANSFER_OUT | ➖ | Boshqa filialga jo'natish |
| PRODUCTION_IN | ➕ | Ishlab chiqarish natijasi |
| PRODUCTION_OUT | ➖ | Ishlab chiqarish uchun sarflangan |
| AUDIT_ADJUSTMENT | ➕/➖ | Inventarizatsiya tuzatishi |
| MANUAL_IN | ➕ | Qo'lda kiritish |
| MANUAL_OUT | ➖ | Qo'lda chiqarish |

## Jurnal ustunlari

| Ustun | Tavsif |
|-------|--------|
| Sana/Vaqt | Harakatning aniq vaqti |
| Ingredient | Qaysi ingredient |
| Tur | Harakat turi |
| Miqdor | Qancha (+/-) |
| Qoldiq | Harakatdan keyin qoldiq |
| Narx | O'sha vaqtdagi narx (UZS) |
| Summa | Miqdor × narx |
| Manba | Hujjat raqami yoki buyurtma # |
| Xodim | Amalga oshirgan |

## Davr xulosasi

```
Boshlang'ich qoldiq:   50 kg
+ Xaridlar:            30 kg
- Savdo ayirishlari:   25 kg
- Chiqindilar:          2 kg
+ Filialdan qabul:      5 kg
- Filialga jo'natma:    3 kg
─────────────────────────────
Yakuniy qoldiq:        55 kg
```

---

### 3.12 Yetkazib beruvchilar / Suppliers & Purchase Orders

## Yetkazib beruvchi qo'shish

| Maydon | Majburiy |
|--------|----------|
| Kompaniya nomi | ✅ |
| Telefon | ✅ |
| Email | ⬜ |
| Manzil | ⬜ |
| INN/STIR | ⬜ |
| To'lov muddati | ⬜ |

## PO yaratish / Creating Purchase Order

1. **"Yangi xarid buyurtmasi / New PO"** tugmasini bosing
2. Yetkazib beruvchi, sana, yetkazish sanasi kiriting
3. Ingredientlarni qo'shing (miqdor va narx)
4. **"Tasdiqlash"** yoki **"DRAFT saqlash"**

## PO holatlari

| Holat | Tavsif |
|-------|--------|
| DRAFT | Tahrirlash mumkin |
| CONFIRMED | Tasdiqlandi, yetkazish kutilmoqda |
| PARTIALLY_RECEIVED | Qisman qabul qilindi |
| RECEIVED | To'liq qabul, inventar yangilandi |
| CANCELLED | Bekor qilindi |

## To'lov kuzatuvi

| Holat | Tavsif |
|-------|--------|
| UNPAID | To'lanmagan — qarz mavjud |
| PARTIALLY_PAID | Qisman to'langan |
| PAID | To'liq to'langan |

---

### 3.13 Zallar va Stollar / Tables, Halls & Reservations

## Tablar

| Tab | Tavsif |
|-----|--------|
| **Operations** | Stol amaliyotlari |
| **Management** | Zallar va stollarni yaratish |
| **Real-time** | Stollar holati real vaqtda |
| **Location** | Joylashuv ierarxiyasi |
| **Pricing** | Narxlash va biznes qoidalari |

## Zal yaratish

1. Back Office → Stollar → **"Zal qo'shish"**
2. Nom ("Asosiy zal", "VIP", "Teras"), sig'im, tartib raqami kiriting
3. Saqlash

## Stol holatlari (POS'da)

| Holat | Rang | Tavsif |
|-------|------|--------|
| FREE | 🟢 Yashil | Bo'sh |
| OCCUPIED | 🔴 Qizil | Band, faol buyurtma bor |
| RESERVED | 🟡 Sariq | Bron qilingan |
| BILL_REQUESTED | 🟠 To'q sariq | Hisob so'raldi |

## Stol amaliyotlari

| Amal | Tavsif |
|------|--------|
| Open Table | Bo'sh stolni ochish |
| Transfer | Buyurtmani boshqa stolga ko'chirish |
| Merge | Bir nechta stolni birlashtirish |
| Split | Hisobni guruhlar bo'yicha bo'lish |
| View Bill | Joriy hisobni ko'rish |

## Joylashuv ierarxiyasi

```
Filial (Branch)
└── Qavat (Floor)
    └── Zona (Zone)
        └── Xona (Room)
            └── Quyi xona (Sub-room)
```

## Narxlash qoidalari

| Qoida | Tavsif |
|-------|--------|
| Service Charge | Xizmat uchun foiz ustama (%) |
| Cover Charge | Mehmon boshiga kirish to'lovi (UZS) |
| Minimum Spend | Minimal sarflash talabi (UZS) |

```
Subtotal
+ Cover Charge (mehmonlar soni × narx)
+ Service Charge (subtotal × %)
- Depozit
= Yakuniy hisob
```

## Bron yaratish / Creating Reservation

| Maydon | Majburiy |
|--------|----------|
| Mijoz ismi | ✅ |
| Telefon | ✅ |
| Sana | ✅ |
| Vaqt | ✅ |
| Stol | ✅ |
| Mehmonlar | ⬜ |
| Izoh | ⬜ |

## Bron holatlari

| Holat | Tavsif |
|-------|--------|
| PENDING | Kutilmoqda |
| CONFIRMED | Tasdiqlangan |
| ARRIVED | Mijoz keldi |
| COMPLETED | Xizmat ko'rsatildi |
| CANCELLED | Bekor qilindi |
| NO_SHOW | Mijoz kelmadi |

---

### 3.14 Xodimlar va Smenalar / Staff & Shifts

## Xodim qo'shish forma maydonlari

| Maydon | Majburiy | Cheklov |
|--------|----------|---------|
| Ism | ✅ | Min 2, max 50 belgi; faqat harflar |
| Familiya | ✅ | Min 2, max 50 belgi |
| Telefon | ✅ | +998XXXXXXXXX, tizimda noyob |
| Rol | ✅ | CASHIER / COOK / WAITER / BRANCH_MANAGER |
| PIN | ✅ | 4 yoki 6 raqam, noyob |
| Email | ⬜ | |
| Maosh | ⬜ | |

> Yangi PIN faqat bir marta ko'rsatiladi — xodimga yetkazing!

## Xodim ustida amallar (⋮ menyu)

| Amal | Tavsif |
|------|--------|
| Ko'rish | Profil read-only rejimda |
| Tahrirlash | Ma'lumotlarni o'zgartirish |
| Rol o'zgartirish | Yangi rol tayinlash |
| Faoliyat jurnali | Shaxsiy harakatlar tarixi |
| PIN tiklash | Yangi PIN generatsiya |
| Faolsizlashtirish | Tizimdan bloklash |
| O'chirish | Butunlay o'chirish (qaytarib bo'lmaydi) |

## Rollar

| Rol | Standart ruxsatlar |
|-----|---------------------|
| BRANCH_MANAGER | Barcha Back Office ruxsatlari |
| CASHIER | POS: buyurtma, to'lov, smena |
| COOK | KDS: ko'rish va holat o'zgartirish |
| WAITER | Buyurtma olish |

## Smena bo'limi

**Faol smenalar:** Hozir ishlayotgan xodimlar ro'yxati — smena boshlangan vaqt, davomiyligi.

**Smena tarixi:** Yopilgan barcha smenalar — sana, kirish/chiqish, davomiylik, kassa seansi.

**Smena yopish (menejer tomonidan):** Faol xodim yonidagi "Close" tugmasi.

## Audit Logs

Back Office → Staff → Audit Logs — tizimda kim, qachon, nima qilganini kuzatish.

| Filter | Variantlar |
|--------|-----------|
| Modul | Menu / Orders / Inventory / Staff / Finance |
| Daraja | Info / Warning / Error |
| Xodim | Kim tomonidan |
| Sana | Oraliq |

---

### 3.15 Moliya va Kassa seanslari / Finance & Sessions

## Tablar

| Tab | Tavsif |
|-----|--------|
| **Overview** | Umumiy balans va hisobot |
| **Sessions** | Kassa seanslari |
| **Vendors** | Yetkazib beruvchilar to'lovlari |
| **Payments** | Barcha to'lovlar |
| **Transactions** | Kirim/chiqim tranzaksiyalar |
| **Accounts** | Hisoblar |
| **Reports** | Moliyaviy hisobotlar |

## KPI Kartalar

| Karta | Rang | Tavsif |
|-------|------|--------|
| Total Balance | Yashil | Barcha hisoblar bo'yicha balans |
| Cash Balance | Ko'k | Faqat Cash Account yig'indisi |
| Today Income | Yashil + | Bugungi jami tushum |
| Today Expenses | Qizil − | Bugungi jami xarajatlar |

## Seans ochish / Starting a Session

1. Finance → Sessions → **"Yangi seans"**
2. Kassir tanlang, boshlang'ich naqd miqdor kiriting
3. **"Seans boshlash"**

> Bir vaqtda faqat bitta faol seans bo'lishi mumkin.

## Seans holatlari

| Holat | Tavsif |
|-------|--------|
| OPEN | Faol smena |
| CLOSE_REQUESTED | Yopish jarayoni boshlangan |
| CLOSED | Smena yakunlandi |

## Z-Hisobot tarkibi

| Bo'lim | Ma'lumot |
|--------|---------|
| Seans ma'lumoti | Raqam, kassir, vaqt oralig'i |
| Savdo jami | Har bir to'lov usuli bo'yicha |
| Qaytarishlar | Refund summasi |
| Chegirmalar | Jami berilgan chegirma |
| Naqd harakatlar | CASH_IN / CASH_OUT |
| Kassa qoldig'i | Hisoblangan vs kutilgan |
| Top 5 mahsulot | Eng ko'p sotilganlar |

## Hisob turlari

| Tur | Tavsif |
|-----|--------|
| 💵 Cash Account | Kassadagi naqd pul |
| 💳 Card Terminal | Karta to'lovi terminal |
| 🏦 Bank Account | Biznes bank hisobi |
| 🚚 Delivery Cash | Delivery buyurtmalardan yig'ilgan naqd |

---

### 3.16 Sozlamalar / Settings

## 8 Tab

| Tab | Tavsif |
|-----|--------|
| **General** | Ish vaqtlari, til, valyuta, vaqt mintaqasi |
| **Payment** | To'lov usullari |
| **Tax** | Soliq (OFD) |
| **Orders** | Buyurtma sozlamalari |
| **Delivery** | Yetkazib berish |
| **Printing** | Printer va chek |
| **Notifications** | Bildirishnomalar |
| **Security** | Xavfsizlik |

## General Tab

**Ish Vaqtlari:** Har kun uchun ochilish/yopilish vaqti.

**Mintaqaviy sozlamalar:**

| Sozlama | Variantlar |
|---------|-----------|
| Valyuta | UZS, USD, EUR, RUB |
| Vaqt mintaqasi | Asia/Tashkent (GMT+5) va boshqalar |
| Til | O'zbek, Русский, English |
| Sana formati | DD/MM/YYYY, MM/DD/YYYY, YYYY-MM-DD |
| Vaqt formati | 24 soatlik, 12 soatlik |

## Payment Tab

| Usul | Faollashtirish | Sozlama |
|------|----------------|---------|
| 💵 Naqd | ✅ | — |
| 💳 Karta | ✅ | Terminal model |
| 📱 Payme | ✅ | Merchant ID, Secret |
| 📱 Click | ✅ | Service ID, Merchant ID |
| 🏦 Bank o'tkazma | ✅ | Hisob raqami |
| 🔖 Qarz | ⚙️ | Chegara summasi |

## Security Tab

| Sozlama | Tavsif |
|---------|--------|
| Sessiya muddati | Daqiqalarda (standart: 480 = 8 soat) |
| PIN uzunligi | 4 yoki 6 raqam |
| Muvaffaqiyatsiz urinish | Bloklashgacha urinishlar soni |
| Bloklash muddati | Daqiqalarda (standart: 5) |
| IP cheklash | Faqat belgilangan IP'lardan kirish |

## Integratsiyalar

| Tur | Integratsiyalar |
|-----|----------------|
| To'lov | Payme, Click, Uzum Bank, Humo |
| Yetkazish | Yandex Food, Express24, Uzum Market |
| Soliq | OFD (SOLIQ.UZ) |
| POS | Mobile Waiter, Self-Service Kiosk |

---

### 3.17 Oshxona / Kitchen Management

## Tablar

| Tab | Tavsif |
|-----|--------|
| **Stations** | Stantsiyalar ro'yxati |
| **Routing** | Marshrutlash qoidalari |
| **Settings** | KDS sozlamalari |
| **Monitor** | Real-time monitoring |
| **Analytics** | Oshxona tahlili |

## Tipik stantsiyalar

| Stantsiya | Vazifa | Misol mahsulotlar |
|-----------|--------|------------------|
| 🔥 Issiq / Hot | Qovurilgan, pishirilgan | Kabob, lag'mon, osh |
| ❄️ Sovuq / Cold | Salat, desert | Salatlar, muzqaymoq |
| 🍹 Bar | Ichimliklar | Choy, qahva, sharbat |
| 🍣 Sushi | Yapon oshxonasi | Rollar, sashimi |

## Routing

- Kategoriya bo'yicha: barcha o'sha kategoriya mahsulotlari → stantsiyaga
- Mahsulot darajasida override: kategoriya sozlamasidan ustun turadi

## Monitor Tab

| Ustun | Tavsif |
|-------|--------|
| Stantsiya | Stantsiya nomi |
| Kutayotgan | PENDING holat buyurtmalar soni |
| Tayyorlanayotgan | PREPARING holat |
| O'rtacha vaqt | O'rtacha tayyorlash vaqti |

## Stantsiya holatlari

| Holat | Tavsif |
|-------|--------|
| ACTIVE | Buyurtma qabul qiladi |
| INACTIVE | Vaqtincha to'xtatilgan |
| DELETED | O'chirilgan |

---

### 3.18 Mijozlar / Customer Management & CRM

## KPI Kartalar

| Karta | Tavsif |
|-------|--------|
| Total Customers | Jami mijozlar soni |
| VIP Customers | VIP mijozlar soni va foizi |
| Total Revenue | Barcha mijozlardan jami tushum |
| Avg Lifetime Value | Mijoz boshiga o'rtacha umrbod qiymat |

## Tablar

| Tab | Tavsif |
|-----|--------|
| Database | Mijozlar ro'yxati |
| Analytics | Mijozlar tahlili |
| Loyalty | Sodiqlik dasturi |
| Marketing | Marketing kampaniyalari |
| Insights | Chuqur tahlil (RFM) |

## Mijoz darajalari / Customer Tiers

| Daraja | Tavsif |
|--------|--------|
| BRONZE | Yangi / past xarid |
| SILVER | O'rta darajali doimiy |
| GOLD | Yuqori xarid |
| PLATINUM | Premium |
| VIP | Maxsus status |

## Sodiqlik dasturi / Loyalty Program

**Ball yig'ish:** Har 1,000 UZS sarflash uchun N ball.

**Daraja chegaralari:**

| Daraja | Minimum ball | Afzalliklar |
|--------|-------------|-------------|
| BRONZE | 0 | Standart |
| SILVER | 5,000 | +10% ball koeffitsienti |
| GOLD | 15,000 | +20%, tug'ilgan kun chegirmasi |
| PLATINUM | 30,000 | +30%, bepul yetkazish |
| VIP | Qo'lda | Maxsus xizmat |

## RFM Segmentatsiyasi

| Segment | Tavsif | Harakat |
|---------|--------|---------|
| Champions | Tez-tez, ko'p sarflaydi | VIP, maxsus taklif |
| Loyal | Muntazam | Ball ko'paytirish |
| At Risk | Avval faol, kamaydi | Qaytarish kampaniyasi |
| Lost | Uzoq vaqt kelmagan | Reactivation SMS |
| New | Birinchi marta | Xush kelibsiz chegirma |

---

### 3.19 Rezervatsiyalar / Reservations

## KPI Kartalar

| Karta | Tavsif |
|-------|--------|
| Jami | Barcha rezervatsiyalar |
| Bugun | Bugungi rezervatsiyalar |
| Kutilmoqda | Tasdiqlanmagan |
| Tasdiqlangan | Tasdiqlangan bronlar |
| Depozit | Jami depozit summasi |

## Rezervatsiya holatlari

| Holat | Tavsif |
|-------|--------|
| Kutilmoqda | Yangi so'rov |
| Tasdiqlangan | Menejer tasdiqlagan |
| Keldi | Mehmon keldi |
| Tugallangan | Ziyofat yakunlandi |
| Bekor qilingan | Bekor qilindi |
| Kelmadi | No-show |

## Yangi rezervatsiya yaratish

| Maydon | Majburiy | Cheklov |
|--------|----------|---------|
| Ism | ✅ | Min 2, max 100 belgi |
| Telefon | ⬜ | +998XXXXXXXXX |
| Sana | ✅ | O'tgan sana tanlanmaydi |
| Vaqt | ✅ | Filial ish vaqti chegarasida |
| Mehmonlar soni | ✅ | Min 1, max 999 |
| Davomiylik | ✅ | 15–480 daqiqa (standart: 60) |
| Stol | ✅ | Kamida bitta |
| Depozit | ⬜ | 0–10,000,000 UZS |

---

### 3.20 Analitika / Analytics & BI

## Global Filtr Paneli

| Filtr | Variantlar |
|-------|-----------|
| Sana oralig'i | Bugun / Hafta / Oy / Yil / Maxsus |
| Filial | Bir yoki bir nechta filial |
| Mahsulot kategoriyasi | Ma'lum kategoriya |
| To'lov usuli | Naqd / Karta / Payme / Click |
| Buyurtma turi | Dine-in / Takeaway / Delivery |

## Savdo KPI Kartalar

| Ko'rsatkich | Tavsif |
|-------------|--------|
| Jami savdo | Tanlangan filiallar va davr tushumi |
| Buyurtmalar soni | Yakunlangan buyurtmalar |
| O'rtacha chek | Jami savdo ÷ buyurtmalar soni |
| Yangi mijozlar | Birinchi marta tashrif buyurganlar |

## Vaqt tahlili / Heatmap

- X o'qi: Hafta kunlari
- Y o'qi: Soatlar (00–23)
- Rang: Quyuqroq = ko'p buyurtma

## Eksport formatlari

| Format | Tavsif |
|--------|--------|
| Excel (XLSX) | To'liq jadval, pivot uchun |
| CSV | Tashqi BI vositalar uchun |
| PDF | Chop etish uchun |

> Ma'lumotlar 5 daqiqada bir yangilanadi.

---

## 4. POS Terminal

POS Terminal — kassir va ofitsiant uchun buyurtma qabul qilish va to'lov tizimi.

---

### 4.1 Kirish va PIN / Login & PIN Auth

## 1-bosqich: Xodim tanlash

Dark ko'rinishdagi ekran — "Kim ishlamoqda?" sarlavhasi va faol xodimlar 5 ustunli grid.

| Lavozim | Rang |
|---------|------|
| MANAGER | Binafsha |
| CASHIER | Yashil |
| WAITER | Ko'k |
| COOK | To'q sariq |

## 2-bosqich: PIN kirish

- **Chap panel (40%):** Xodim avatari, ism, lavozim, telefon
- **O'ng panel (60%):** 4 ta nuqta ko'rsatkichi, raqamli numpad
- 4-raqam kiritilganda **avtomatik** tekshiriladi
- **"Meni eslab qolish (24 soat)"** — sessiyani localStorage'ga saqlaydi

## Xatolar

| Xato | Sabab |
|------|-------|
| Noto'g'ri PIN-kod | PIN tasdiqlanmadi |
| Kamida 4 ta raqam kerak | 4 raqamdan kam |
| Server bilan bog'lanib bo'lmadi | Network xatosi |

## Muvaffaqiyatli kirishdan keyin

- Faol shift mavjud → **Buyurtma turi tanlash**
- Faol shift yo'q → **Smena ochish** modali

---

### 4.2 Smena ochish / Opening a Shift

## Modal tuzilmasi

**Chap qism — Smena ma'lumotlari:**
- Xodim ismi, smena raqami (avtomatik), boshlanish sanasi/vaqti

**O'ng qism — Boshlang'ich naqd pul:**
- Tez summalar: 50K, 100K, 200K, 500K UZS
- Numpad (summa 0 bo'lishi mumkin)

## Muvaffaqiyatli ochishdan keyin

Shift localStorage'da saqlanadi:

| Maydon | Qiymat |
|--------|--------|
| id | UUID |
| shiftNumber | Smena raqami |
| beginningCash | Boshlang'ich naqd |
| status | `open` |

## Smena ochish huquqlari

| Rol | Smena ochish |
|-----|-------------|
| CASHIER | ✅ O'z smenasini |
| WAITER | ✅ O'z smenasini |
| BRANCH_MANAGER | ✅ Istalgan xodim nomidan |

> Bir vaqtda faqat bitta faol smena bo'lishi mumkin.

## CASH_IN / CASH_OUT (smena davomida)

| Operatsiya | Qachon kerak | Huquq |
|-----------|-------------|-------|
| CASH_IN | Qo'shimcha naqd, kiritish | CASHIER, BRANCH_MANAGER |
| CASH_OUT | Inkassatsiya, xarajat | BRANCH_MANAGER |

Z-hisobotda alohida qator sifatida ko'rsatiladi.

---

### 4.3 Buyurtma yaratish / Creating Orders

## Buyurtma turi tanlash

| Tur | Rang | Natija |
|-----|------|--------|
| Dine-in | Yashil | Zal sxemasiga o'tiladi |
| Takeaway | Ko'k | To'g'ridan menyu ekraniga |
| Delivery | Binafsha | Alohida modul |

## Zal sxemasi statistikasi

| Karta | Ma'no |
|-------|-------|
| Jami stollar | Barcha stollar soni |
| Bo'sh | Mavjud stollar — yashil |
| Band | Band stollar — qizil |
| Rezerv | Bron qilingan — sariq |
| Band % | Band ÷ Jami × 100 |

## Stol bosganda

| Stol holati | Natija |
|-------------|--------|
| Bo'sh | Mehmonlar soni modali |
| Band | Mavjud buyurtma yuklanadi |
| Rezerv | Rezervatsiya tafsilotlari |

## Menyu — Mahsulot turlari

| Tur | Bosish natijasi |
|-----|----------------|
| Simple | Savatga darhol |
| Weighted ⚖️ | Og'irlik kiritish modali |
| Variant | Variant tanlash modali |

## Savat hisob formulasi

```
subtotal = Σ (narx × miqdor)
discountAmount = subtotal × chegirmaFoiz/100
subtotalAfterDisc = subtotal - discountAmount
serviceCharge = subtotalAfterDisc × serviceChargeRate / 100
total = subtotalAfterDisc + serviceCharge + roomFixedCharge
```

## Chegirma modali

| Chegirma | Menejer tasdiq |
|---------|----------------|
| 5% | ❌ Yo'q |
| 10% | ❌ Yo'q |
| 15% | ✅ Kerak 🛡️ |
| 20% | ✅ Kerak 🛡️ |
| 5,000 UZS | ❌ Yo'q |
| 10,000 UZS | ❌ Yo'q |
| 20,000 UZS | ✅ Kerak 🛡️ |

## Options menyu (⋮)

| Element | Ko'rinish sharti | Natija |
|---------|-----------------|--------|
| Stolni ko'chirish | Dine-in + faol buyurtma | Transfer modal |
| Ofitsant o'zgartirish | Faol buyurtma | O'zgartirish modal |
| Mijozni biriktirish | Har doim | CRM bog'lash |
| Izoh qo'shish | Har doim | Note modal |
| Check chiqarish | Har doim | Chek ko'rish |
| Chegirma berish | Kassir + savat | Discount modal |
| Buyurtmani bekor qilish | Kassir + savat | Tasdiq dialogi |
| Rasmlarni ko'rsatish | Har doim | Rasm toggle |
| Smena ma'lumotlari | Har doim | Smena info modal |

## Ofitsant (WAITER) farqlari

- Buyurtma turi avtomatik Dine-in
- Smena ochish modali ko'rsatilmaydi
- "To'lovga o'tish" o'rniga "Oshxonaga yuborish"
- "Hisob so'rash" tugmasi mavjud
- Chegirma va bekor qilish yo'q

---

### 4.4 To'lov qabul qilish / Processing Payments

## To'lov usullari (6 ta)

| Usul | Ikonka | Backend metod |
|------|--------|---------------|
| Naqd | 💵 | CASH |
| Karta | 💳 | CARD |
| Bank o'tkazma | 🏦 | BANK_TRANSFER |
| Payme | 📱 | PAYME |
| Click | 📱 | CLICK |
| Qarz | 📝 | DEBT |

## Modal tuzilmasi

**Chap ustun:**
- Subtotal, Chegirma, To'langan, Qolgan
- To'lov usuli tugmalari
- To'lovlar tarixi

**O'ng ustun:**
- Numpad
- Tezkor summalar: Aniq, 50K, 100K, 200K
- "To'lov qo'shish" va "Buyurtmani yakunlash"

## Hisob bo'lish / Split Bill

| Shablonlar | 2, 3, 4, 5, 6 kishiga teng |
|-----------|--------------------------|
| Maxsus | Foiz (%) yoki Summa (UZS) |
| Kishi | Min 2, max 10 |

---

### 4.5 Smena yopish / Closing Shift & Z-Report

## 1-bosqich: Xulosa

**Savdo xulosasi (3 karta):**

| Karta | Rang |
|-------|------|
| Jami savdo | Yashil gradient |
| Buyurtmalar | Ko'k gradient |
| O'rtacha chek | Binafsha gradient |

## 2-bosqich: Naqd pul hisoblash

**Kutilayotgan naqd:** Boshlang'ich naqd + Naqd savdo

**Farq ko'rsatkichi:**

| Holat | Rang | Belgi |
|-------|------|-------|
| ±100 UZS — to'g'ri | Yashil | ✅ To'g'ri |
| Ortiqcha | Ko'k | ⚠️ Ortiqcha |
| Kamlik | Qizil | ⚠️ Kamlik |

## Smena yopish huquqlari

| Rol | O'z smenasi | Boshqa smenasi |
|-----|-------------|----------------|
| CASHIER | ✅ | ❌ |
| WAITER | ✅ | ❌ |
| BRANCH_MANAGER | ✅ | ✅ Force Close |

## Z-Hisobot tarkibi

| Bo'lim | Maydonlar |
|--------|----------|
| Sarlavha | Filial, smena #, kassir, sana |
| Savdo xulosasi | Jami, naqd, karta, QR, kredit |
| Qaytarishlar | Soni va summasi |
| Chegirmalar | Jami chegirma summasi |
| CASH_IN/OUT jami | Barcha harakatlar |
| Kutilgan naqd | Boshlang'ich + naqd savdo − CASH_OUT |
| Haqiqiy naqd | Kassir kiritgan |
| Farq | Haqiqiy − Kutilgan |
| Top 5 mahsulot | Eng ko'p sotilganlar |

---

### 4.6 Rezervatsiyalar (POS)

## POS Rezervatsiyalar ko'rinishi

POS → Buyurtma turi ekrani → **"Rezervatsiyalar"** qizil tugmasi.

## Rezervatsiya holatlari

| Holat | Tavsif |
|-------|--------|
| PENDING | Yangi, tasdiqlanmagan |
| CONFIRMED | Tasdiqlangan |
| SEATED | Mijoz o'tirdi |
| COMPLETED | Xizmat yakunlandi |
| CANCELLED | Bekor qilindi |
| NO_SHOW | Kelmadi |

## Rezervatsiya yaratish (POS'dan)

1. Mijoz ismi, telefon
2. Sana, vaqt, mehmonlar soni
3. Stol tanlash
4. Saqlash

---

## 5. Kitchen Display System (KDS)

---

### 5.1 KDS Overview & Login

## KDS nima?

**Kitchen Display System (KDS)** — oshxona uchun maxsus full-screen veb-ilova. POS yoki Back Office'dan kelgan buyurtmalarni real vaqtda oshxona ekranida ko'rsatadi. Oshpazlar va stansiya xodimlari buyurtmalarni ekrandan kuzatib, har bir pozitsiyani tayyor deb belgilaydilar.

> **1-rasm:** KDS kirish ekrani — qora fon, markazda "Kitchen Display" sarlavhasi, orange ChefHat ikonasi

## Login / Kirish

KDS alohida ilova sifatida ochiladi (brauzer yoki to'liq ekran). Kirish uchun:

| Maydon | Tavsif |
|--------|--------|
| Email | Xodim emaili (Back Office'da sozlangan) |
| Parol | Xodim paroli (ko'z ikonasi bilan ko'rish mumkin) |
| Kirish tugmasi | Orange, ChefHat ikonasi, yuklanganda spinner |

**Xato holati:** Email yoki parol noto'g'ri bo'lsa qizil xabar ko'rsatiladi: `"Email yoki parol noto'g'ri"`

**Versiya:** `Biznex KDS v2.0` — ekran pastida ko'rsatiladi.

## KDS bosh ekrani tuzilmasi

Muvaffaqiyatli kirish keyin KDS ikkita qismdan iborat:

1. **Yuqori panel (Status Tabs)** — 4 ta holat tabi + joriy vaqt soat
2. **Asosiy maydon** — Buyurtma kartalar grid ko'rinishida

> **2-rasm:** KDS asosiy ekrani — 4 holat tab (Yangi, Tayyorlanmoqda, Tayyor, Bekor qilingan) va o'ng tomonda soat

## 4 Status Tab

| Tab | Holat (API) | Rang | Tavsif |
|-----|-------------|------|--------|
| **Yangi** | `NEW` | Qizil | POS'dan yangi kelgan buyurtmalar |
| **Tayyorlanmoqda** | `IN_PROGRESS` | To'q sariq | Oshxona ishlamoqda |
| **Tayyor** | `READY` | Yashil | Berish yoki yetkazishga tayyor |
| **Bekor qilingan** | `CANCELLED` | Qizil (och) | Bekor qilingan buyurtmalar |

Har bir tab ichida sonlar ko'rsatiladi (masalan: **Yangi: 5**). Faol tab to'liq rang bilan ajralib turadi.

## Soat / Vaqt ko'rsatkichi

O'ng tomonda real vaqt soat: `02:45 PM` formatida va sana `Mon, 24 Apr` ko'rinishida. Har soniyada yangilanadi.

---

### 5.2 Buyurtmalar / Managing Kitchen Orders

## Buyurtma karta tuzilmasi

Har bir buyurtma 280px kenglikdagi karta ko'rinishida. Kartalar eng qadimiydan yangi tartibda joylashadi (FIFO — birinchi kelgan, birinchi ketadi).

> **3-rasm:** Buyurtma kartasi — yuqorida rangli chiziq (yashil=Yangi, to'q sariq=Tayyorlanmoqda, ko'k=Tayyor, qizil=Bekor), buyurtma raqami, taymer, mahsulotlar ro'yxati

### Karta yuqori qismi (Header)

| Element | Tavsif |
|---------|--------|
| **Ikon** | 📦 = Olib ketish (Takeaway), 🍴 = Stol (Dine-in) |
| **#Buyurtma raqami** | ORD prefiksi olib tashlangan, faqat qisqa raqam |
| **Taymer badge** | Buyurtma kelganidan beri o'tgan vaqt (MM:SS formatida) |
| **3 nuqta menyu** | ⋮ — qo'shimcha amallar |
| **Stol/Tur** | "Stol" (dine-in) yoki "Olib ketish" (binafsha rang) |

## Taymer rang signallari

| Vaqt | Rang | Mazmun |
|------|------|--------|
| 0 – 4 daqiqa | 🟢 Yashil | Normal, muddatida ketmoqda |
| 5 – 9 daqiqa | 🟡 Sariq | Ehtiyot bo'ling |
| 10+ daqiqa | 🔴 Qizil | Kechikmoqda — tezlashish kerak |

## Mahsulotlar (Items)

Har bir mahsulot alohida qator:

| Element | Ko'rinishi |
|---------|-----------|
| **Miqdor × Nom** | `2x Lavash pizza` (qalin qora) |
| **Eslatma / Note** | Qizil, katta harflar: `SABZI QO'SHMANG` (allergiya belgisi kabi) |
| **Modifierlar** | Kichik kulrang matn: `Qo'shimcha sous`, `Oz tuz` |
| **Variant** | Kichik kulrang: `Katta o'lcham` |
| **Tayyor belgisi** | O'ng tomonda doira tugma — bosilsa yashil ✓ bo'ladi |

**Tayyor belgilash:** Har bir mahsulotni alohida tayyor deb belgilash mumkin. Belgilangan mahsulot:
- Yashil fon (`bg-green-50`)
- Matn ustidan chiziladi (strikethrough)
- Yashil ✓ doira tugma faollashadi

Qayta bosish → tayyor belgisi olinadi (toggle).

## Karta pastki qismi (Footer)

```
Jami: 3 ta          Tayyor: 2/3
[        TAYYOR (BUMP)         ]
```

| Holat | Tugma matni | Tugma rangi |
|-------|-------------|-------------|
| NEW | **BOSHLASH** | Ko'k (`bg-blue-600`) |
| IN_PROGRESS (hammasi tayyor emas) | **TAYYOR (BUMP)** | Ko'k |
| IN_PROGRESS (hammasi tayyor ✓) | **TAYYOR (BUMP)** | Yashil + pulsirlovchi animatsiya |
| READY | **BERILDI** | Qoraga yaqin (`bg-gray-700`) |
| CANCELLED | **BEKOR QILINGAN** | Qizil och, bosilmaydi |

## Holat o'tish (Bump jarayoni)

```
NEW ──[BOSHLASH]──► IN_PROGRESS ──[BUMP]──► READY ──[BERILDI]──► (arxiv)
```

Tugma bosilganda KDS avtomatik ravishda keyingi tabga o'tadi:
- `NEW → IN_PROGRESS`: "Tayyorlanmoqda" tabiga o'tadi
- `IN_PROGRESS → READY`: "Tayyor" tabiga o'tadi

## 3 Nuqta Menyu (Recall & Boshqaruv)

| Menyu bandı | Ko'rinish sharti | Amal |
|-------------|------------------|------|
| Back to New Orders | NEW dan boshqa holatlarda | Buyurtmani NEW ga qaytaradi |
| Back to Tayyorlanmoqda | READY/COMPLETED holatida | IN_PROGRESS ga qaytaradi |
| Back to Done | CANCELLED holatida | READY ga qaytaradi |
| **Cancel Order** | CANCELLED emas | Buyurtmani CANCELLED qiladi (qizil) |
| Kechikishi kutilmoqda | IN_PROGRESS holatida | Belgilash (hozircha placeholder) |
| Print Order | Har doim | Chop etish (`window.print()`) |

> **4-rasm:** 3 nuqta menyusi ochiq holda — "Cancel Order" qizil rang bilan ajralib turadi

---

### 5.3 Stansiyalar / Stations & Routing

## KDS ko'rinishlari (Views)

KDS header qismida 4 ta ko'rinish (view) mavjud:

| Tugma | Ko'rinish | Tavsif |
|-------|-----------|--------|
| **All Orders** | `all-orders` | Barcha faol buyurtmalar grid'da |
| **Station View** | `station` | Faqat tanlangan stansiya buyurtmalari |
| **Expediter** | `expediter` | Yig'ish va chiqarish nazorati |
| **All Day Summary** | `all-day-summary` | Umumiy son hisobi |

## Station View — Stansiya Ko'rinishi

> **5-rasm:** Station View — yashil gradient header "Grill Station — 4 Orders Active", quyida buyurtma kartalar

Station View faolida stansiya tanlov dropdown paydo bo'ladi:

| Stansiya | Label |
|----------|-------|
| `all` | All Stations |
| `grill` | Grill |
| `fry` | Fry |
| `salad` | Salad |
| `drinks` | Drinks |
| `dessert` | Dessert |

**Ishlash prinsipi:** Faqat o'sha stansiyaga tegishli mahsulotlar bo'lgan buyurtmalar ko'rsatiladi. Bir buyurtmada boshqa stansiya mahsulotlari bo'lsa — ular ko'rinmaydi (filtrlangan).

**Saralash:** Ushlab qo'yilgan (held) buyurtmalar oxirida, qolganlari yoshi bo'yicha (eng qadimiy birinchi).

**Bo'sh holat:** "✨ All Clear! No orders for this station"

## Back Office'da Stansiya Sozlash

1. Back Office → Oshxona → **"Stansiya qo'shish"** tugmasi
2. To'ldiriladigan maydonlar: Nom, rang, printer IP manzili, tartib raqami
3. Har bir menyu mahsulotiga stansiya belgilanadi
4. Routing: Kategoriya yoki individual mahsulot darajasida

---

### 5.4 Expediter Ko'rinishi / Expediter View

> **6-rasm:** Expediter View — to'q (#0F172A) fon, binafsha header, buyurtma progress bar, har bir item uchun stansiya va holat

**Expediter View** — tayyor buyurtmalarni stol/mijozga chiqarish nazorati uchun. Odatda oshxona menedjer yoki expediter xodimi foydalanadi.

## Ekran tuzilmasi

**Header:** Binafsha gradient — "Expediter View — Order Assembly & Dispatch Control"

**Buyurtma kartalar (har biri):**

| Element | Tavsif |
|---------|--------|
| **Buyurtma raqami** | Katta qora raqam |
| **Stol raqami** | Kulrang badge (agar dine-in) |
| **Order turi** | Binafsha badge: Dine-in / Takeout / Delivery / Uber Eats / Yandex |
| **Mijoz ismi** | Kulrang badge (agar belgilangan) |
| **Progress** | `2/4` — nechta item tayyor |
| **Taymer** | Daqiqalar soni, rang bo'yicha: yashil (<5), sariq (5-10), qizil (≥10) |

**Progress bar:** Ko'k rangli chiziq, 100% bo'lsa yashilga o'tadi

## Item Holatlari (Expediter ichida)

Har bir item 2 kolonnali grid'da:

| Holat | Fon rangi | Ko'rsatilishi |
|-------|-----------|---------------|
| `new` | Kulrang (`slate-900/50`) | ⚫ Pending |
| `in-progress` | Ko'k (`blue-900/50`) | 🔵 Cooking (pulsirlovchi) |
| `completed` | Yashil (`emerald-900/50`) | ✅ Ready |

Har bir item: miqdor badge, nom, stansiya nomi (kichik harflar, uppercase)

## Bump to Dispatch

```
Barcha itemlar COMPLETED ─► "✓ ORDER READY - BUMP TO DISPATCH" (yashil)
Hali tayyor bo'lmaganlar ─► "Waiting for N more items..." (kulrang, bosilmaydi)
```

Buyurtma fon rangi ham o'zgaradi:
- Hammasi tayyor: `bg-emerald-950` + to'q yashil chegara
- 10+ daqiqa: `bg-red-950` + qizil chegara  
- 5–9 daqiqa: `bg-yellow-950` + sariq chegara
- Normal: `bg-slate-800` + kulrang chegara

---

### 5.5 All Day Summary va 86-qilish

> **7-rasm:** All Day Summary — to'q fon, to'q sariq header, mahsulotlar jadvali: Item Name / Total Needed / Completed (yashil) / Remaining (sariq/qizil)

## All Day Summary nima?

Barcha faol buyurtmalardagi mahsulotlar yig'indisi. Oshxona menedjer yoki liniya oshpazi umumiy rasmni bir qarashda ko'rishi uchun.

## Jadval ustunlari

| Ustun | Tavsif | Rang |
|-------|--------|------|
| **Item Name** | Mahsulot nomi + progress bar | Oq |
| **Total Needed** | Barcha buyurtmalardagi jami miqdor | Oq (katta raqam) |
| **Completed** | Tayyor belgilangan miqdor | 🟢 Yashil |
| **Remaining** | Qolgan (Total − Completed) | Rang bo'yicha |

**Remaining rang mantiqi:**
- `0` qolgan → Kulrang (hammasi tayyor)
- `1–5` qolgan → Sariq (yakunlanmoqda)
- `6+` qolgan → Qizil (ko'p qoldi)

**Progress bar:** Har bir mahsulot nomi yonida yashil to'ldirish chiziq (% completion)

**Saralash:** Remaining bo'yicha kamayish tartibida — eng ko'p qolgan mahsulot yuqorida

## 86-qilish (Out of Stock)

> **8-rasm:** 86 tasdiqlash modali — qizil AlertTriangle ikonasi, ogohlantirish matni, "Confirm 86" va "Cancel" tugmalari

**86** — oshxona termini, mahsulotni tugab qolganini bildiradi.

**Jarayon:**
1. Kursor mahsulot qatoriga borganda **"86"** tugmasi paydo bo'ladi (hover effekti)
2. Bosish → Tasdiqlash modali ochiladi:
   > *"You are about to mark "Lavash pizza" as out of stock. This will mark ALL pending instances of this item across all orders."*
3. **"Confirm 86"** (qizil) — mahsulot barcha buyurtmalarda `86'd` belgilanadi
4. **"Cancel"** — bekor qilish, hech narsa o'zgarmaydi

**Natija:** O'sha mahsulot barcha faol buyurtmalarda va yangi buyurtmalar olishda "Mavjud emas" holatiga o'tadi.

## Bo'sh holat xabarlari

| Ko'rinish | Bo'sh holat |
|-----------|-------------|
| Yangi tab | "Buyurtmalar yo'q — Yangi buyurtmalar kutilmoqda" |
| Tayyorlanmoqda | "Tayyorlanayotgan buyurtmalar yo'q" |
| Tayyor | "Tayyor buyurtmalar yo'q" |
| Bekor qilingan | "Bekor qilingan buyurtmalar yo'q" |
| All Orders View | "🍳 No Active Orders — Kitchen is all caught up!" |
| Expediter View | "🎯 No Orders to Expedite — All orders dispatched!" |
| All Day Summary | "📊 No Items Yet — Summary will appear as orders come in" |

---

## 6. Kiosk & Online Menu

---

### 6.1 Self-Service Kiosk

**URL:** `/kiosk`

Mijozlar o'zlari buyurtma berishi uchun to'liq ekranli ilovа.

## 7 Ekran oqimi

| Ekran | Tavsif |
|-------|--------|
| Welcome | Tilni tanlash (UZ/RU/EN) |
| Order Type | Zal / Olib ketish |
| Menu | Kategoriya + mahsulotlar |
| Product Detail | Modifikatorlar, miqdor |
| Cart | Savat, buyurtmani ko'rish |
| Payment | To'lov usuli tanlash |
| Confirmation | Buyurtma raqami |

## Kiosk sozlamalari

| Sozlama | Tavsif |
|---------|--------|
| Idle Timeout | Faolsizlik vaqti (default: 60 soniya) |
| Ad Slides | Reklama slaydlari |
| Table Select | Stol tanlash imkoni |

---

### 6.2 Online Menu

**URL:** `/menu/`

QR kod, havola yoki NFC orqali kirish. Faqat ko'rish, buyurtma berish imkoni sozlanadi.

## 5 Sahifa

| Sahifa | Tavsif |
|--------|--------|
| Bosh sahifa | Restoran nomi va logotip |
| Menyu | Kategoriyalar va mahsulotlar |
| Mahsulot | Tafsilot, rasm, tavsif |
| Savat | Buyurtma yig'ish |
| Tasdiqlash | Buyurtma raqami |

## Til qo'llab-quvvatlashi

URL parametri: `?lang=uz`, `?lang=ru`, `?lang=en`

## QR kod generatsiyasi

Back Office → Menyu → **"QR kod"** — har bir stol uchun alohida QR kod yuklab olish.

---

## 7. Head Office Panel

Head Office — korporativ boshqaruv markazi.

**URL:** `https://dev.core.biznex.uz/head-office`  
**Kerakli rol:** `CLIENT_OWNER`, `PLATFORM_ADMIN`

---

### 7.1 Head Office Dashboard

## Davr filtri

| Tugma | Qamrov |
|-------|--------|
| Bugun | Joriy kun 00:00 dan hozirga |
| Hafta | Dushanba — hozir |
| Oy | 1-sana — hozir |
| Yil | 1-yanvar — hozir |

## Agregat KPI Kartalar

| Karta | Icon | Rang | Tavsif |
|-------|------|------|--------|
| Jami savdo | 💰 | Yashil | Barcha filiallar tushumi |
| Faol filiallar | 🏪 | Ko'k | Smena ochiq filiallar soni |
| Jami buyurtmalar | 🛒 | Binafsha | Barcha filiallar buyurtmalar |
| Faol xodimlar | 👥 | To'q sariq | Hozir aktiv xodimlar |

## Filiallar solishtirmasi

| Ustun | Tavsif |
|-------|--------|
| Filial nomi | Bosib Back Office'ga o'tish |
| Bugungi savdo | UZS |
| Buyurtmalar | Soni |
| O'rtacha chek | Jami ÷ Soni |
| Holat | 🟢 Ochiq / 🔴 Yopiq |
| Smena kassiri | Xodim ismi |

## Savdo grafigi

- Ko'p chiziqli (multi-line) — har bir filial o'z rangi bilan
- Granulariyasi: soat / kun / oy / yil

## Yangilash

- Avtomatik: Har 5 daqiqada
- Qo'lda: 🔄 tugmasi bilan

---

### 7.2 Tashkilot profili / Organization Profile

## Profil maydonlari

**Asosiy:**

| Maydon | Majburiy |
|--------|----------|
| Tashkilot nomi | ✅ |
| Yuridik nom | ✅ |
| Logotip (JPG/PNG, max 2MB) | ⬜ |

**Aloqa:** Telefon, Email, Veb-sayt, Manzil

**Yuridik:** INN/STIR, Bank hisobi, Bank nomi

## Cheklovlar

| Cheklov | Tavsif |
|---------|--------|
| Tahrirlash roli | Faqat CLIENT_OWNER va PLATFORM_ADMIN |
| Tashkilot o'chirish | Faqat PLATFORM_ADMIN |
| Obuna tugaganda | Yangi filial va xodim qo'shish bloklanadi |

---

### 7.3 Filiallar / Branches Management

## Filiallar ro'yxati

| Ustun | Tavsif |
|-------|--------|
| Filial nomi | Havola (Back Office ga) |
| Manzil | Jismoniy joylashuv |
| Menejer | Mas'ul BRANCH_MANAGER |
| Holat | 🟢 Faol / 🔴 Nofaol |
| Xodimlar | Faol xodimlar soni |
| Bugungi savdo | UZS |

## Yangi filial yaratish

| Maydon | Majburiy |
|--------|----------|
| Filial nomi | ✅ |
| Manzil | ✅ |
| Telefon | ✅ |
| BRANCH_MANAGER (email) | ✅ |
| Valyuta | ✅ (standart: UZS) |

Saqlashdan keyin BRANCH_MANAGER email orqali kirish ma'lumotlarini oladi.

## Filiallar soni limiti

| Reja | Limit |
|------|-------|
| Starter | 1 filial |
| Professional | 5 filial |
| Enterprise | Cheksiz |

## Deaktivatsiya cheklovlari

- Faol smenalar bo'lsa, deaktivatsiyadan oldin yopish kerak
- Oxirgi filialni o'chirib/deaktiv qilib bo'lmaydi

---

### 7.4 Moliya / Finance Overview

## KPI Kartalar

| Ko'rsatkich | Tavsif |
|-------------|--------|
| 💰 Jami savdo | Barcha filiallar tushumi |
| 📈 O'sish % | Avvalgi davr bilan solishtirma |
| 🧾 O'rtacha chek | Tashkilot bo'yicha |
| 💸 Qaytarishlar | Refund summasi va soni |
| 🎫 Chegirmalar | Jami berilgan chegirma |

## Filiallar bo'yicha jadval

| Filial | Savdo | Buyurtmalar | O'rtacha chek | Qaytarish | Chegirma |
|--------|-------|-------------|---------------|-----------|---------|
| ... | X UZS | X | X UZS | X UZS | X UZS |

## Davr filtrlari

Bugun / Kecha / Bu hafta / Bu oy / Chorak / Yil / Maxsus (maks. 1 yil)

## Tranzaksiyalar jadvali

| Ustun | Tavsif |
|-------|--------|
| Vaqt | Tranzaksiya vaqti |
| Filial | Qaysi filial |
| Buyurtma # | Bog'liq buyurtma |
| Kassir | Kim qabul qildi |
| Summa | UZS |
| To'lov usuli | Naqd / Karta / Payme / Click |
| Holat | ✅ / 🔴 / ↩️ |

## Qaytarishlar tahlili

Yuqori qaytarish → mahsulot sifati, xodim xatolari, yoki narx muammolari.

## Soliq hisobotlari

| Ko'rsatkich | Tavsif |
|-------------|--------|
| Jami fiskal cheklar | Barcha filiallardan |
| OFD yuborildi | Muvaffaqiyatli uzatilgan |
| OFD xato | Yuborilmagan cheklar |

---

### 7.5 Analitika / Analytics & BI

(Batafsil — Back Office 3.20 bo'limiga qarang. Head Office versiyasi barcha filiallarni qamraydi.)

## Top mahsulotlar jadvali

| Ustun | Tavsif |
|-------|--------|
| # | O'rin raqami |
| Mahsulot nomi | Menyu elementi |
| Kategoriya | Mahsulot guruhi |
| Sotilgan | Jami miqdor |
| Summa | Jami tushum |
| Top filial | Qaysi filialda ko'p sotilgan |

## Filiallar reytingi

Ustun sarlavhasini bosib istalgan mezon bo'yicha saralash.

---

### 7.6 Korporativ Xodimlar / Corporate Staff

## Xodimlar ro'yxati

- Filial bo'yicha filtrlash
- Rol bo'yicha filtrlash
- Holat: ACTIVE / INACTIVE / FIRED

## Role Modal

| Rol | Daraja | Asosiy ruxsatlar |
|-----|--------|-----------------|
| Owner | Egasi | To'liq kirish |
| Manager | Menejer | Back Office to'liq |
| Accountant | Buxgalter | Moliya va hisobotlar |
| Cashier | Kassir | POS terminal |
| Chef | Oshpaz | KDS |
| Stockkeeper | Omborchi | Inventar |

## Ruxsatlar daraxti (modul/resurs/amal)

```
Modul (masalan: Finance)
├── Resurs (masalan: Transactions)
│   ├── Ko'rish ✅/❌
│   ├── Yaratish ✅/❌
│   ├── Tahrirlash ✅/❌
│   └── O'chirish ✅/❌
```

---

### 7.7 Korporativ Menyu / Corporate Menu

## Filial selector va tablar

| Tab | Tavsif |
|-----|--------|
| Kategoriyalar | Menyu toifalari |
| Mahsulotlar | Barcha mahsulotlar |
| Qo'shimchalar | Modifier guruhlari |
| Combolar | To'plamlar |
| Reseptlar | Tex kartalar |

## Copy Menu funksiyasi

Bir filialning menyusini boshqa filialga nusxalash.

## Global Menu Push

```
Korporativ Menyu → O'zgarish kiriting
     ↓
"Filiallarga Tarqatish" tugmasi
     ↓
Filiallar tanlash (hammasi yoki alohida)
     ↓
Konfirmatsiya → Push amalga oshirildi
```

> Push paytida filialda mavjud mahsulotlar **o'chirilmaydi** — faqat yangi/o'zgartirilganlar yangilanadi.

## Schedule Push

Ma'lum vaqtga rejalashtirilgan push. Push History'da barcha o'tgan pushlar ko'rsatiladi.

---

### 7.8 Markaziy Ombor / Central Inventory

## 4 Tab

| Tab | Tavsif |
|-----|--------|
| Ingredientlar | Xom ashyo ro'yxati |
| Ishlab chiqarish aktlari | Yarim tayyor mahsulotlar |
| Retsept narxlash | Food Cost tahlili |
| Zaxira harakatlari | Kirim/chiqim tarixi |

## Ingredient forma bo'limlari (5 bo'lim)

1. Asosiy ma'lumotlar (nom, SKU, kategoriya)
2. O'lchov birligi
3. Yo'qotish (Cold Loss %, Hot Loss %)
4. Minimal qoldiq chegarasi
5. Freeze toggle (muzlatib saqlash)

## Recipe Costing

| Ko'rsatkich | Rang | Baholash |
|-------------|------|----------|
| Food Cost < 30% | 🟢 Yashil | Yaxshi |
| Food Cost 30–40% | 🟡 Sariq | O'rtacha |
| Food Cost > 40% | 🔴 Qizil | Yuqori |

---

### 7.9 Korporativ Chegirmalar / Corporate Discounts

## Chegirma turlari

| Tur | Tavsif |
|-----|--------|
| Percentage | Foizli chegirma |
| Fixed | Sobit summa |

## Chegirma doirasi

- Barcha filiallarga
- Tanlangan filiallarga

## Chegirma holatlari

| Holat | Tavsif |
|-------|--------|
| Active | Faol |
| Scheduled | Rejalashtirilgan |
| Inactive | O'chirilgan |
| Expired | Muddati o'tgan |

> Hozirda mock data — to'liq implementatsiya kelajakda.

---

### 7.10 Korporativ Moliya / Corporate Finance

## KPI Kartalar

| Karta | Tavsif |
|-------|--------|
| 💰 Jami Daromad | Barcha filiallar tushumi |
| 📊 Jami Buyurtmalar | Soni |
| 🧾 O'rtacha Chek | Tashkilot bo'yicha |
| 📈 O'sish % | Foizda |

## Moliyaviy hisobotlar (4 tur)

| Hisobot | Tavsif |
|---------|--------|
| Profit & Loss | Daromad, xarajat, sof foyda |
| Balance Sheet | Aktiv/passivlar holati |
| Cash Flow | Pul oqimi tahlili |
| Tax Summary | Soliq xulosasi |

---

## 8. Admin Panel

Admin Panel — Biznex jamoasining ichki boshqaruv vositasi.

**URL:** `https://dev.core.biznex.uz/admin`  
**Rol:** Faqat `PLATFORM_ADMIN`

---

### 8.1 Dashboard — Admin Panel

## 4 KPI Karta

| Karta | Tavsif |
|-------|--------|
| Total Clients | Jami restoran mijozlari |
| Monthly Revenue | Oylik daromad |
| Active Subscriptions | Faol obunalar |
| Rented Devices | Ijaradagi qurilmalar |

## Grafiklar

- **Top 10 Revenue Clients** — gorizontal bar chart
- **Client Growth** — oylik o'sish grafigi (joriy yil)

## So'nggi mijozlar

5 ta eng yangi ro'yxat. **Tizim holati:** All Systems Operational, Support Tickets, Critical Tickets.

---

### 8.2 Mijozlar / Clients Management

## Mijoz jadvali (7 ustun)

| Ustun | Tavsif |
|-------|--------|
| Mijoz | Ism va tashkilot |
| Reja | Obuna rejasi |
| Status | ACTIVE / TRIAL / SUSPENDED |
| Filiallar | Soni |
| Xodimlar | Soni |
| Oxirgi faollik | Sana |
| Amallar | ⋮ menyu |

## 6 ta mijoz amali (⋮ menyu)

| Amal | Tavsif |
|------|--------|
| Add Rental Devices | Qurilma biriktirish |
| Apply Discount | Chegirma berish |
| Change Subscription Date | Obuna sanasi o'zgartirish |
| Pin to Employee | Xodimga tayinlash |
| Edit Client | Tahrirlash |
| Delete Client | O'chirish |

## Mijoz qo'shish modali (4 bo'lim)

1. Shaxsiy ma'lumotlar (ism, telefon, email, parol)
2. Tashkilot (nomi, obuna rejasi)
3. Manzil (shahar, viloyat, koordinatalar)
4. Jamoa (Sales Manager, Tech Supporter)

---

### 8.3 Obuna rejalari / Plans & Pricing

## Reja kartasi tuzilmasi

| Element | Tavsif |
|---------|--------|
| Reja nomi va rang | Masalan: "Enterprise" qizil |
| Narx | UZS/USD |
| Xususiyatlar ro'yxati | ✓ belgisi bilan |
| Cheklovlar | Max Terminals / Users / Products |
| Popular badge | Ko'k "Popular" belgisi |

## Mavjud rejalar

Starter (yashil), Standard (ko'k), Pro (binafsha), Premium (to'q sariq), Business (indigo), Enterprise (qizil), Free (kulrang)

## Create/Edit Plan modali

| Maydon | Tavsif |
|--------|--------|
| Nom | Reja nomi |
| Narx + valyuta | UZS yoki USD |
| Xususiyatlar | Vergul bilan ajratilgan ro'yxat |
| Max Terminals | -1 = Unlimited |
| Max Users | -1 = Unlimited |
| Max Products | -1 = Unlimited |
| Popular toggle | Ko'k "Popular" badge |
| Active toggle | Faol/nofaol |

---

### 8.4 Qurilmalar ijarasi / Device Rental Management

## 5 KPI Karta

| Karta | Tavsif |
|-------|--------|
| Total Devices | Jami qurilmalar |
| Rented Out | Ijaradagi |
| In Stock | Mavjud |
| Maintenance | Ta'mirda |
| Total Value | Jami qiymat |

## Status oqimi

```
IN_STOCK → RENTED → IN_STOCK
         ↓
     MAINTENANCE
```

## Qurilma turlari

- Printer (thermal)
- Router
- POS Monoblock

---

### 8.5 Qurilmalar ombori / Devices Warehouse

## 2 Tab

| Tab | Tavsif |
|-----|--------|
| Inventory | Barcha qurilmalar inventar ro'yxati |
| Transactions | Harakatlar tarixi |

## 5 Tranzaksiya turi

| Tur | Tavsif |
|-----|--------|
| Purchase | Xarid |
| Rental | Ijaraga berish |
| Return | Qaytarish |
| Maintenance | Ta'mirga berish |
| Transfer | Ko'chirish |

---

### 8.6 Xodimlar / Employees Management

## Lavozimlar

Senior Support, Support Engineer, Junior Support, Marketing Manager, Sales Manager, Administrator

## 4 KPI Karta

Total, Support Team, Active, With Permissions

## Xodim profili

- Samaradorlik ko'rsatkichlari
- Maosh
- KPI progress
- Biriktirilgan mijozlar

## Ruxsatlar (2 ustunli checkboxlar)

View/Edit/Delete Clients, Support, Devices, Marketing, Analytics, Plans boshqaruvi

---

### 8.7 Tech Support Management

## 4 KPI Karta

Jami chiptalar, Hal qilingan, O'rtacha vaqt, Performance%

## 7 Chipta turi

Mobile/Web App, System/Server, Cloud Services, Documentation, Hardware/Devices, Wi-Fi/Network, Other

## Status oqimi

```
Pending → In Progress → Resolved → Closed
```

## Performance formula

```
Performance = Resolved / Total × 100
```

---

### 8.8 Marketing Management

## 4 KPI Karta

Jami kampaniyalar, Yuborildi, Konvertatsiya %, Yangi leads

## 3 Kanal

| Kanal | Tavsif |
|-------|--------|
| Email Campaigns | HTML/matn email |
| SMS Marketing | Maqsadli SMS |
| Push Notifications | Mobile push |

## Active Leads

| Issiqligi | Rang |
|-----------|------|
| Hot | 🔴 Qizil |
| Warm | 🟡 Sariq |
| Cold | 🔵 Ko'k |

## Kampaniya statistikasi

| Ko'rsatkich | Tavsif |
|-------------|--------|
| Yuborildi | Nechta mijozga |
| Yetdi | Muvaffaqiyatli % |
| Ochildi | Ochilgan (email) |
| Konvertatsiya | Kampaniyadan buyurtma berganlar |

---

### 8.9 Analitika / Platform Analytics

## 4 KPI Karta

| KPI | Qiymat | O'sish |
|-----|--------|--------|
| Total Transactions | 1.2M | +15% |
| Total Revenue | 48M UZS | +24% |
| Active Users | 3,247 | +12% |
| Growth Rate | 18% YoY | — |

> To'liq grafik va tahlil keyingi versiyada.

---

## 9. Playwright MCP Qo'llanma

---

### 9.1 Fayl va papka tuzilmasi

## docs/screenshots/ papka strukturasi

```
docs/screenshots/
├── 01-getting-started/
│   ├── login.png
│   ├── hub-page.png
│   └── ...
├── 02-back-office/
│   ├── dashboard.png
│   └── ...
├── 03-pos-terminal/
├── 04-kds/
├── 05-head-office/
├── 06-admin-panel/
├── 07-kiosk/
└── 08-online-menu/
```

**Jami:** 101 ta screenshot, 8 mavzu bo'yicha.

## Nomlash konventsiyasi

- Kichik harflar
- Defis bilan ajratilgan
- Mavzu prefiksi: `dashboard-main.png`, `pos-login.png`

---

### 9.2 Screenshot olish workflow

## Playwright MCP buyruqlari

| Buyruq | Tavsif |
|--------|--------|
| `navigate_page` | Sahifaga o'tish |
| `wait_for` | Element yoki vaqt kutish |
| `click` | Elementni bosish |
| `fill_form` | Forma to'ldirish |
| `take_screenshot` | Screenshot olish |

## Login ketma-ketligi

```
1. navigate_page: https://dev.core.biznex.uz/back-office
2. wait_for: login form
3. fill_form: email = admin@platform.uz, password = admin123
4. click: Kirish tugmasi
5. wait_for: dashboard loaded
6. take_screenshot: dashboard-main.png
```

## Sifat talablari

- O'lcham: 1440×900 px (desktop)
- Format: PNG
- Fon: Toza, real ma'lumotlar bilan
- Siqish: max 300KB

---

### 9.3 Playwright MCP sozlash

## Talablar

- Claude Code + Playwright MCP plugin
- Chrome/Chromium brauzeri
- Biznex dev muhitiga kirish

## MCP holati tekshirish

Claude Code'da: `/mcp` buyrug'i → barcha ulangan MCP serverlar ro'yxati

## Brauzer o'lchamini sozlash

```
resize_page: width=1440, height=900
```

## Sessiya boshqaruvi

- Login bir marta, sessiya 8 soat davom etadi
- Cookie'lar brauzer sessiyasida saqlanadi
- Yangi sessiyada qayta login kerak

---

*Hujjat oxiri — Biznex Cloud to'liq texnik dokumentatsiya*

*Oxirgi yangilash: 2026-04-23*
