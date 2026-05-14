# Biznex Internal Operations — Feature Backlog

> Biznex POS qurilmalari ijarasi/sotuvi boshqaruv tizimi.
> Admin panel (web) + O'rnatuvchi mobil ilova.

---

## Legend

- **[WEB]** — Admin panel (web)
- **[MOB]** — O'rnatuvchi mobil ilova (Flutter/React Native)
- **[API]** — Backend API
- **[DB]** — Database migration
- Priority: P0 (critical) > P1 (high) > P2 (medium) > P3 (low)

---

## Modul 1: Rollar va Huquqlar

> Hozir faqat PLATFORM_ADMIN bor. Yangi rollar kerak.

| # | Task | Type | Priority | Status |
|---|------|------|----------|--------|
| 1.1 | Yangi rollar yaratish: ADMIN_DIRECTOR, ACCOUNTANT, SALES_MANAGER, WAREHOUSE_WORKER, INSTALLER | [API][DB] | P0 | Todo |
| 1.2 | Rol-huquq matritsasi (permission matrix) implement qilish | [API] | P0 | Todo |
| 1.3 | 4-ko'zlar prinsipi: o'z harakatini o'zi tasdiqlash taqiqlash | [API] | P0 | Todo |
| 1.4 | Admin panelda rol boshqaruvi sahifasi | [WEB] | P1 | Todo |
| 1.5 | Keycloak-da yangi rollar va realm role mapping | [API] | P0 | Todo |

---

## Modul 2: Qurilmalar (Devices) — Kengaytirish

> Mavjud: oddiy device CRUD. Kerak: dynamic types, partiyalar, narx tarixi.

| # | Task | Type | Priority | Status |
|---|------|------|----------|--------|
| 2.1 | Device Types entity — dynamic qurilma turlari (nomi, ikonka, tavsif, default rasm) | [API][DB] | P0 | Todo |
| 2.2 | Device Types CRUD sahifasi admin panelda | [WEB] | P0 | Todo |
| 2.3 | Device Batch (partiya) entity — tur, soni, sana, supplier, dona narxi, holat, qadoq | [API][DB] | P0 | Todo |
| 2.4 | Device Batch sahifasi — partiya qo'shish, tarix ko'rish | [WEB] | P0 | Todo |
| 2.5 | Kengaytirilgan device statuslar: yangi_qadoqli, yangi_qadoqsiz, eski_yaxshi, eski_yomon, chiqarilgan | [API][DB] | P1 | Todo |
| 2.6 | Partiya bo'yicha narx tarixi hisoboti | [WEB] | P2 | Todo |
| 2.7 | FIFO/LIFO narx strategiyasi sozlamasi | [API][WEB] | P2 | Todo |

---

## Modul 3: Sklad (Warehouse) — Kengaytirish

> Mavjud: markaziy sklad CRUD. Kerak: xodim skladi, transit, tasdiqlash.

| # | Task | Type | Priority | Status |
|---|------|------|----------|--------|
| 3.1 | O'rnatuvchi shaxsiy sklad entity (EmployeeStock) | [API][DB] | P0 | Todo |
| 3.2 | O'rnatuvchi shaxsiy sklad sahifasi admin panelda — har bir xodimning qoldig'i | [WEB] | P0 | Todo |
| 3.3 | TRANSIT status — sklad chiqarish -> qabul qilish jarayoni | [API][DB] | P0 | Todo |
| 3.4 | 4-ko'zlar: ombor xodimi chiqaradi, o'rnatuvchi mobilda tasdiqlaydi | [API][MOB] | P0 | Todo |
| 3.5 | Transit timeout — tasdiqlanmasa admin-ga ogohlantirish | [API] | P1 | Todo |
| 3.6 | Sklad -> Xodim chiqarish sahifasi (ombor xodimi uchun) | [WEB] | P0 | Todo |
| 3.7 | Mobilda "Qabul qildim" tasdiqlash ekrani | [MOB] | P0 | Todo |
| 3.8 | Kunlik sklad moslik tekshiruvi — avtomatik solishtirish | [API] | P2 | Todo |
| 3.9 | Sklad qoldiq real-time dashboard | [WEB] | P1 | Todo |

---

## Modul 4: Shartnomalar (Contracts) — Yangi

> Butunlay yangi modul. Barcha operatsiyalar shunga bog'liq.

| # | Task | Type | Priority | Status |
|---|------|------|----------|--------|
| 4.1 | Contract entity — raqam, sana, mijoz, filial, ijara/sotuv, qurilmalar, summa, oylik | [API][DB] | P0 | Todo |
| 4.2 | ContractDevice entity — shartnomaga biriktirilgan qurilmalar ro'yxati | [API][DB] | P0 | Todo |
| 4.3 | Shartnoma CRUD API | [API] | P0 | Todo |
| 4.4 | Shartnoma yaratish sahifasi — to'liq forma | [WEB] | P0 | Todo |
| 4.5 | Shartnomalar ro'yxati sahifasi — filter, qidiruv | [WEB] | P0 | Todo |
| 4.6 | Shartnoma detail sahifasi — qurilmalar, to'lovlar, tarix | [WEB] | P1 | Todo |
| 4.7 | Ijaradan sotuvga o'tish — eski yopiladi, yangi yaratiladi, havola qo'yiladi | [API][WEB] | P1 | Todo |
| 4.8 | Shartnoma unique raqam generatsiya | [API] | P1 | Todo |
| 4.9 | O'rnatuvchi biriktirish va ustanovka summasi (faqat manager/admin) | [API][WEB] | P0 | Todo |
| 4.10 | Shartnoma tasdiqlash workflow — o'rnatuvchi yaratgan -> manager/admin tasdiqlaydi | [API] | P0 | Todo |

---

## Modul 5: O'rnatish (Installation) — Yangi

> Butunlay yangi modul. Mobil ilova asosiy funksiyasi.

| # | Task | Type | Priority | Status |
|---|------|------|----------|--------|
| 5.1 | Installation entity — shartnoma, o'rnatuvchi, sana, status, GPS, foto, imzo | [API][DB] | P0 | Todo |
| 5.2 | Installation lifecycle API — yaratish -> bajarish -> tasdiqlash | [API] | P0 | Todo |
| 5.3 | Admin panelda o'rnatishlar ro'yxati va detail | [WEB] | P1 | Todo |
| 5.4 | GPS toggle va foto toggle sozlamalari (Super Admin) | [API][WEB] | P1 | Todo |
| 5.5 | Admin tasdiqlash workflow — "O'rnatildi, tasdiq kutilmoqda" -> "Tasdiqlandi" | [API][WEB] | P0 | Todo |

### Mobil ilova — O'rnatish

| # | Task | Type | Priority | Status |
|---|------|------|----------|--------|
| 5.6 | Mobil ilova skeleti — auth, navigation, splash | [MOB] | P0 | Todo |
| 5.7 | Login ekrani — Keycloak BFF auth | [MOB] | P0 | Todo |
| 5.8 | Vazifalar ro'yxati — "Yangi vazifa" ko'rish | [MOB] | P0 | Todo |
| 5.9 | O'rnatish jarayoni ekrani — step-by-step wizard | [MOB] | P0 | Todo |
| 5.10 | "Yetib keldim" — GPS koordinata yozish + manzil radius tekshirish | [MOB] | P0 | Todo |
| 5.11 | Qurilma tanlash — necha dona, qaysi tur, yangi/eski | [MOB] | P0 | Todo |
| 5.12 | To'lov kiritish — summa, to'lov turi (naqd/o'tkazma) | [MOB] | P0 | Todo |
| 5.13 | Foto biriktirish (kamera/galeriya) | [MOB] | P1 | Todo |
| 5.14 | Mijoz imzosi — mobil ekranda imzo olish | [MOB] | P1 | Todo |
| 5.15 | O'rnatish yakunlash va yuborish | [MOB] | P0 | Todo |

---

## Modul 6: Vozvrat (Return) — Yangi

> Butunlay yangi modul.

| # | Task | Type | Priority | Status |
|---|------|------|----------|--------|
| 6.1 | Return entity — mijoz, shartnoma, qurilmalar, holat, sabab, summa | [API][DB] | P1 | Todo |
| 6.2 | Return CRUD API — vozvrat yaratish, tasdiqlash | [API] | P1 | Todo |
| 6.3 | Vozvrat sahifasi admin panelda | [WEB] | P1 | Todo |
| 6.4 | Vozvrat sabab — majburiy matn | [API] | P1 | Todo |
| 6.5 | Device qaytarish yo'nalishi — markaziy sklad yoki xodim skladi | [API] | P1 | Todo |
| 6.6 | Mobilda vozvrat yaratish ekrani | [MOB] | P1 | Todo |

---

## Modul 7: Moliya (Finance) — Yangi (Admin uchun)

> Hozirgi finance modul tenant uchun. Bu Biznex ichki moliyasi.

| # | Task | Type | Priority | Status |
|---|------|------|----------|--------|
| 7.1 | Mijoz oylik to'lovlari entity — avtomatik "to'lash kerak" belgilash | [API][DB] | P0 | Todo |
| 7.2 | Mijoz to'lovlari ro'yxati va qarzdorlar sahifasi | [WEB] | P0 | Todo |
| 7.3 | Qarzdorlik eslatma — SMS/push | [API] | P2 | Todo |
| 7.4 | O'rnatuvchi yig'gan pul entity — naqd/o'tkazma, topshirish statusi | [API][DB] | P0 | Todo |
| 7.5 | O'rnatuvchi pul yig'ish — mobilda qayd qilish | [MOB] | P0 | Todo |
| 7.6 | Kassir tasdiqlash — o'rnatuvchi topshirdi, kassir qabul qildi | [API][WEB] | P0 | Todo |
| 7.7 | Tafovut alarm — manager summasi != o'rnatuvchi summasi | [API] | P1 | Todo |
| 7.8 | Kunlik kassa yopilishi — o'rnatuvchi kun oxirida topshiradi | [MOB][API] | P1 | Todo |
| 7.9 | Supplier entity (admin kontekst) — nomi, kontakt, to'lov shartlari | [API][DB] | P1 | Todo |
| 7.10 | Supplier to'lovlari — avans, qoldiq, muddati, qarz | [API][WEB] | P1 | Todo |
| 7.11 | Supplier sahifasi admin panelda | [WEB] | P1 | Todo |
| 7.12 | Xodim ish haqi moduli — oylik, KPI, hisobot | [API][WEB] | P2 | Todo |

---

## Modul 8: Hisobotlar (Reports)

| # | Task | Type | Priority | Status |
|---|------|------|----------|--------|
| 8.1 | Moliyaviy hisobot — tushum, supplier qarz, mijoz qarz, sof foyda | [API][WEB] | P1 | Todo |
| 8.2 | Sklad hisoboti — qurilma turi qoldig'i, harakatlar tarixi | [API][WEB] | P1 | Todo |
| 8.3 | Xodim samaradorligi — necha o'rnatish, qancha summa, vozvratlar | [API][WEB] | P2 | Todo |
| 8.4 | Mijozlar hisoboti — faol shartnomalar, ijara/sotuv, LTV | [API][WEB] | P2 | Todo |
| 8.5 | Excel/PDF eksport | [API][WEB] | P2 | Todo |
| 8.6 | Admin dashboard — asosiy ko'rsatkichlar | [WEB] | P1 | Todo |

---

## Modul 9: Audit Log UI

> Backend mavjud. Admin panelda sahifa kerak.

| # | Task | Type | Priority | Status |
|---|------|------|----------|--------|
| 9.1 | Audit log sahifasi admin panelda — filter, qidiruv | [WEB] | P1 | Todo |
| 9.2 | Audit log: IP, qurilma (mobil/web), eski/yangi qiymat ko'rsatish | [WEB] | P1 | Todo |
| 9.3 | Admin-only: audit log faqat ko'rinadi, o'chirilmaydi | [API] | P0 | Todo |

---

## Modul 10: Mobil Ilova — Umumiy

> O'rnatuvchi xodim uchun mobil ilova (o'rnatish, sklad, pul).

| # | Task | Type | Priority | Status |
|---|------|------|----------|--------|
| 10.1 | Mobil ilova loyiha yaratish (Flutter) | [MOB] | P0 | Todo |
| 10.2 | Auth — Keycloak BFF login/logout/refresh | [MOB] | P0 | Todo |
| 10.3 | Bosh ekran — bugungi vazifalar, statistika | [MOB] | P0 | Todo |
| 10.4 | Shaxsiy sklad ekrani — qo'limdagi qurilmalar | [MOB] | P0 | Todo |
| 10.5 | Qabul qilish — markaziy skladdan kelgan device-ni tasdiqlash | [MOB] | P0 | Todo |
| 10.6 | O'rnatish wizard — 5.9-5.15 tasklar | [MOB] | P0 | Todo |
| 10.7 | Pul yig'ish — mijozdan olgan summani qayd qilish | [MOB] | P0 | Todo |
| 10.8 | Kunlik hisobot — bugun nima qildim | [MOB] | P2 | Todo |
| 10.9 | Push notification — yangi vazifa, transit tasdiq | [MOB] | P1 | Todo |
| 10.10 | Offline rejim — internet yo'qda ishlash, keyin sync | [MOB] | P3 | Todo |

---

## Sozlamalar (Settings)

| # | Task | Type | Priority | Status |
|---|------|------|----------|--------|
| S.1 | GPS majburiy toggle (Super Admin) | [API][WEB] | P1 | Todo |
| S.2 | Foto majburiy toggle (Super Admin) | [API][WEB] | P1 | Todo |
| S.3 | Soft delete — hech narsa o'chirilmasin, faqat yashirilsin | [API] | P0 | Todo |

---

## Bajarish Tartibi (Recommended)

### Sprint 1 (2 hafta): Asos
- 1.1-1.5 Rollar
- 2.1-2.5 Device types + batches
- 9.3 Audit soft rule

### Sprint 2 (2 hafta): Sklad + Shartnoma
- 3.1-3.3, 3.6 Xodim skladi + transit
- 4.1-4.5 Shartnoma CRUD

### Sprint 3 (2 hafta): Mobil MVP + O'rnatish
- 10.1-10.2, 5.6-5.7 Mobil skeleti + auth
- 5.1-5.2 Installation API
- 3.4, 3.7 Transit tasdiqlash (web + mobil)

### Sprint 4 (2 hafta): O'rnatish jarayoni
- 5.8-5.15 Mobil o'rnatish wizard
- 5.3-5.5 Admin tasdiqlash
- 10.3-10.5 Mobil bosh ekran + sklad

### Sprint 5 (2 hafta): Moliya
- 7.1-7.2 Mijoz to'lovlari
- 7.4-7.6 O'rnatuvchi pul yig'ish
- 10.7 Mobil pul yig'ish

### Sprint 6 (2 hafta): Vozvrat + Supplier + Hisobot
- 6.1-6.6 Vozvrat
- 7.9-7.11 Supplier
- 8.1-8.2, 8.6 Asosiy hisobotlar
- 9.1-9.2 Audit log UI

### Sprint 7 (1 hafta): Polish
- 8.3-8.5 Qolgan hisobotlar
- 7.7-7.8, 7.12 Alarm, kassa, ish haqi
- 10.8-10.9 Mobil extras
- S.1-S.2 Sozlamalar

---

## Statistika

- **Jami tasklar:** 74
- **[WEB] tasklar:** 28
- **[MOB] tasklar:** 18
- **[API] tasklar:** 42 (ko'pchiligi WEB/MOB bilan parallel)
- **[DB] tasklar:** 12
- **P0 (critical):** 31
- **P1 (high):** 25
- **P2 (medium):** 13
- **P3 (low):** 1
- **Taxminiy muddat:** 13-14 hafta (1 backend + 1 frontend + 1 mobile dev)
