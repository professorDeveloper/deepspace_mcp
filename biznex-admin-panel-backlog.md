# Biznex Admin Panel — 15 Yangi Sahifa Backlog

> Biznex POS qurilmalari ijarasi/sotuvi boshqaruv tizimi.
> Maqsad: Excel/Google Sheets o'rniga to'liq web tizim.

---

## Hozirgi holat (mavjud sahifalar)

| # | Sahifa | Holat |
|---|--------|-------|
| - | Dashboard | Ishlaydi (real API) |
| - | Clients | Ishlaydi (real API) |
| - | Plans | Ishlaydi (real API) |
| - | Devices Warehouse | Ishlaydi (real API, oddiy CRUD) |
| - | Employees | Ishlaydi (real API) |

---

## Modul A: Qurilma Boshqaruvi (3 sahifa)

> Hozir faqat oddiy device CRUD bor. Qurilma turlari qattiq kodlangan,
> partiya tushunchasi yo'q, narx tarixi yo'q.

### A.1 — Device Types (Qurilma Turlari)

**Nima:** Qurilma turlarini dynamic boshqarish sahifasi.
Hozir turlar qattiq kodlangan (hardcoded). Yangi tur qo'shish uchun kod o'zgartirish kerak.

**Nima qo'shiladi:**
- Turlar ro'yxati jadval (nomi, ikonka, tavsif, qurilmalar soni)
- Yangi tur qo'shish modal (nomi, ikonka tanlash, tavsif, default rasm)
- Tahrirlash, o'chirish (soft delete)
- Qidiruv

**Backend kerak:**
- DeviceType entity (name, icon, description, defaultImage)
- CRUD API: GET/POST/PUT/DELETE /api/v1/admin/device-types

**Natija:** Admin yangi qurilma turi qo'sha oladi — kassa apparati, tablet, UPS va h.k.

---

### A.2 — Device Batches (Qurilma Partiyalari)

**Nima:** Supplierdan kelgan har bir partiyani alohida qayd qilish.
Hozir qurilma qo'shilganda faqat dona qo'shiladi, partiya va narx tarixi yo'q.

**Nima qo'shiladi:**
- Partiyalar ro'yxati jadval (sana, supplier, tur, soni, dona narxi, holat)
- Yangi partiya qo'shish modal (supplier tanlash, qurilma turi, soni, dona narxi, qadoq holati, sana)
- Partiya detail — ushbu partiyadan qaysi qurilmalar qayerda
- Filter: supplier, tur, sana oralig'i

**Backend kerak:**
- DeviceBatch entity (deviceTypeId, quantity, unitPrice, supplier, receivedDate, condition, packagingStatus)
- CRUD API: GET/POST /api/v1/admin/device-batches

**Natija:** Har partiyaning o'z narxi bo'ladi. "200$ ga kelgan 50 ta monoblok" — aniq kuzatiladi.

---

### A.3 — Xodim Skladi (O'rnatuvchi Shaxsiy Ombori)

**Nima:** Har bir o'rnatuvchi xodimning qo'lidagi qurilmalar ro'yxati.
Hozir faqat markaziy sklad bor. O'rnatuvchiga berilgan device kuzatilmaydi.

**Nima qo'shiladi:**
- Xodimlar ro'yxati (har birining qo'lidagi qurilmalar soni)
- Xodimni bosish — uning shaxsiy skladi (qurilmalar ro'yxati, tur, holat, qachon olgan)
- TRANSIT qurilmalar — tasdiqlanmagan, yo'lda turgan
- Statistika: jami, o'rnatilgan, qo'lda qolgan

**Backend kerak:**
- EmployeeStock entity (employeeId, deviceId, status: IN_HAND/TRANSIT/INSTALLED, receivedDate)
- GET /api/v1/admin/employee-stock?employeeId=xxx
- GET /api/v1/admin/employee-stock/summary (barcha xodimlar umumiy)

**Natija:** "Akmalda 5 ta monoblok bor, 2 tasi transit" — aniq ko'rinadi.

---

## Modul B: Sklad Operatsiyalari (1 sahifa)

### B.1 — Sklad Chiqarish va Tasdiqlash

**Nima:** Markaziy ombordan o'rnatuvchiga qurilma berish jarayoni.
Hozir device transaction bor, lekin 4-ko'zlar prinsipi va TRANSIT yo'q.

**Nima qo'shiladi:**
- "Chiqarish" tugmasi — ombor xodimi: qaysi o'rnatuvchi, qancha, qaysi tur
- Chiqarilgan device-lar TRANSIT statusga o'tadi
- O'rnatuvchi tasdiqlamaguncha "Transit" tabda ko'rinadi
- Tasdiqlanganlar "Bajarildi" tabga o'tadi
- Vaqt o'tsa (24 soat) tasdiqlanmagan transit-lar — qizil alert

**Tablar:**
| Tab | Ko'rsatadi |
|-----|-----------|
| Yangi chiqarish | Forma: xodim, qurilmalar, soni |
| Transit | Tasdiq kutayotgan chiqarishlar |
| Bajarildi | Tasdiqlangan chiqarishlar tarixi |

**Backend kerak:**
- DeviceTransfer entity (fromWarehouse, toEmployeeId, devices[], status: TRANSIT/CONFIRMED/REJECTED)
- POST /api/v1/admin/device-transfers (chiqarish)
- PUT /api/v1/admin/device-transfers/{id}/confirm (o'rnatuvchi tasdiqlaydi — mobil)
- GET /api/v1/admin/device-transfers?status=TRANSIT

**Natija:** Ombor xodimi chiqaradi, o'rnatuvchi mobilda tasdiqlaydi. Tasdiqsiz device "havoda" qolmaydi.

---

## Modul C: Shartnomalar (3 sahifa)

> Butunlay yangi. Hozir shartnoma tushunchasi umuman yo'q tizimda.

### C.1 — Shartnomalar Ro'yxati

**Nima:** Barcha shartnomalar ro'yxati — asosiy ish sahifasi.

**Nima qo'shiladi:**
- Jadval: raqam, mijoz, filial, sana, turi (ijara/sotuv), qurilmalar soni, oylik summa, status
- Filter: mijoz, tur (ijara/sotuv), status (faol/yopilgan), sana oralig'i
- Qidiruv: raqam, mijoz nomi
- Status badge: Yangi, Tasdiqlangan, Faol, Yopilgan
- "Yangi shartnoma" tugmasi

**Backend kerak:**
- Contract entity (number, clientId, branchId, type: RENTAL/SALE, status, monthlyPayment, totalAmount, startDate, endDate, assignedInstallerId, notes)
- ContractDevice entity (contractId, deviceTypeId, quantity, condition, unitPrice)
- GET /api/v1/admin/contracts?page=0&size=20&status=ACTIVE

**Natija:** Barcha shartnomalar bir joyda, filter bilan tez topiladi.

---

### C.2 — Shartnoma Yaratish

**Nima:** Yangi shartnoma yaratish — to'liq forma.

**Nima qo'shiladi:**
- Step 1: Mijoz tanlash + filial
- Step 2: Shartnoma turi (ijara/sotuv), sana, raqam (auto-generate)
- Step 3: Qurilmalar qo'shish (turi, soni, yangi/eski, narxi — jadval)
- Step 4: Moliya — yo'l xarajati, ustanovka to'lovi (faqat manager), chegirma, oylik to'lov
- Step 5: O'rnatuvchi biriktirish + o'rnatish sana/vaqti
- Step 6: Tasdiq — hammasi to'g'rimi?

**Backend kerak:**
- POST /api/v1/admin/contracts
- Unique raqam generatsiya (BNX-2026-0001 format)
- Validatsiya: manager/admin tasdiqlashi shart

**Natija:** Shartnoma yaratiladi, o'rnatuvchiga vazifa tushadi.

---

### C.3 — Shartnoma Detail

**Nima:** Bitta shartnomaning to'liq ma'lumoti.

**Nima qo'shiladi:**
- Umumiy ma'lumot karta (mijoz, filial, tur, status, sanalar)
- Qurilmalar jadvali (tur, soni, holat, narx)
- To'lovlar tarixi tab (oylik to'lovlar, to'langan/qarzdor)
- O'rnatish ma'lumoti tab (o'rnatuvchi, sana, GPS, foto, imzo)
- Tarix tab (status o'zgarishlar, audit)
- "Ijaradan sotuvga o'tish" tugmasi (yangi shartnoma yaratadi, eskisini yopadi)
- "Yopish" tugmasi

**Backend kerak:**
- GET /api/v1/admin/contracts/{id}
- GET /api/v1/admin/contracts/{id}/payments
- GET /api/v1/admin/contracts/{id}/installations
- PUT /api/v1/admin/contracts/{id}/convert-to-sale
- PUT /api/v1/admin/contracts/{id}/close

**Natija:** Bitta shartnoma haqida hamma narsa bir sahifada.

---

## Modul D: O'rnatish va Vozvrat (2 sahifa)

### D.1 — O'rnatishlar (Installations)

**Nima:** O'rnatish vazifalari ro'yxati va tasdiqlash.
O'rnatuvchi mobil ilovada vazifani bajaradi, admin panelda manager/admin tasdiqlaydi.

**Nima qo'shiladi:**
- Jadval: shartnoma, mijoz, o'rnatuvchi, sana, status, qurilmalar
- Status filter: Yangi, Yo'lda, Bajarildi (tasdiq kutmoqda), Tasdiqlandi
- Detail modal: GPS koordinata (xaritada), foto galeriya, mijoz imzosi, qurilmalar
- "Tasdiqlash" / "Rad etish" tugmalari
- Statistika: bugun, bu hafta, bu oy

**Backend kerak:**
- Installation entity (contractId, installerId, status, gpsLat, gpsLng, photos[], signature, completedAt, confirmedAt, confirmedBy)
- GET /api/v1/admin/installations
- PUT /api/v1/admin/installations/{id}/confirm
- PUT /api/v1/admin/installations/{id}/reject

**Natija:** Manager o'rnatuvchi haqiqatan borgan-bormaganini, nima qilganini ko'radi va tasdiqlaydi.

---

### D.2 — Vozvratlar (Returns)

**Nima:** Mijozdan qaytarilgan qurilmalar.

**Nima qo'shiladi:**
- Jadval: shartnoma, mijoz, sana, qurilmalar, sabab, status
- "Yangi vozvrat" modal: shartnoma tanlash, qurilmalar (turi, soni, holati), sabab (majburiy), qaytarish summasi
- Vozvrat qilingan qurilma — markaziy skladga yoki xodim skladiga yo'nalishi
- Tasdiqlash workflow

**Backend kerak:**
- Return entity (contractId, devices[], reason, returnAmount, status, returnedToWarehouse/returnedToEmployee)
- CRUD API: /api/v1/admin/returns

**Natija:** Har bir vozvrat sababli, tasdiqlangan, qurilma skladga qaytgan.

---

## Modul E: Moliya (3 sahifa)

### E.1 — Mijoz To'lovlari va Qarzdorlar

**Nima:** Ijara mijozlarining oylik to'lovlari kuzatuvi.
Hozir bu Excel-da yuritiladi.

**Nima qo'shiladi:**
- Jadval: mijoz, shartnoma, oylik summa, to'langan, qarz, oxirgi to'lov sanasi
- Filter: qarzdorlar, to'laganlar, barchasi
- Detail: to'lovlar tarixi (sana, summa, to'lov turi, kim qabul qildi)
- To'lov qo'shish modal (summa, turi: naqd/o'tkazma, sana)
- Qarzdorlik eslatma yuborish tugmasi
- Statistika: jami oylik tushum, yig'ilgan, yig'ilmagan, qarzdorlar soni

**Backend kerak:**
- MonthlyPayment entity (contractId, month, expectedAmount, paidAmount, paidDate, paymentMethod, collectedBy)
- GET /api/v1/admin/monthly-payments?status=OVERDUE
- POST /api/v1/admin/monthly-payments/{id}/record-payment

**Natija:** Qaysi mijoz qarz, qancha yig'ilgan — bir qarashda ko'rinadi.

---

### E.2 — Kassir Tasdiqlash (Pul Topshirish)

**Nima:** O'rnatuvchi mijozdan naqd pul yig'adi. Uni kompaniyaga topshiradi. Kassir tasdiqlaydi.

**Nima qo'shiladi:**
- Jadval: o'rnatuvchi, sana, yig'gan summa, topshirgan summa, tafovut, status
- Status: Yig'ildi, Topshirildi, Tasdiqlandi, Tafovut bor
- "Tasdiqlash" tugmasi — kassir bosadi
- Tafovut alarm — yig'gan != topshirgan bo'lsa qizil alert
- Kunlik yig'ma hisobot

**Backend kerak:**
- EmployeeCollection entity (employeeId, date, collectedAmount, submittedAmount, difference, status, confirmedBy)
- GET /api/v1/admin/employee-collections
- PUT /api/v1/admin/employee-collections/{id}/confirm

**Natija:** O'rnatuvchi 500$ yig'ib 450$ topshirsa — tizim darhol ko'rsatadi.

---

### E.3 — Supplierlar (Yetkazib Beruvchilar)

**Nima:** Qurilma yetkazib beruvchilar va ular bilan hisob-kitob.

**Nima qo'shiladi:**
- Supplier ro'yxati (nomi, kontakt, telefon, qarz qoldig'i)
- Supplier detail: yetkazilgan partiyalar, to'lovlar tarixi, joriy qarz
- To'lov qo'shish modal (summa, sana, turi)
- Qarz statistika: jami qarz, bu oy to'lanishi kerak

**Backend kerak:**
- AdminSupplier entity (name, contactPerson, phone, email, address, paymentTerms)
- AdminSupplierPayment entity (supplierId, amount, date, method, notes)
- CRUD API: /api/v1/admin/suppliers, /api/v1/admin/supplier-payments

**Natija:** Qaysi supplierga qancha qarz — aniq.

---

## Modul F: Hisobot va Nazorat (3 sahifa)

### F.1 — Ish Haqi

**Nima:** Biznex xodimlarining oylik maosh va KPI hisobi.

**Nima qo'shiladi:**
- Xodimlar jadvali: ism, rol, bazaviy maosh, bonus, jami, status
- Oylik hisoblash: bazaviy + KPI bonus
- To'lov tasdiqlash va tarix
- Oylik filter

**Backend kerak:**
- Mavjud AdminEmployee-da baseSalary, monthlyBonus fieldlari bor — kengaytirish
- SalaryPayment entity (employeeId, month, baseSalary, bonus, totalPaid, paidDate)
- GET /api/v1/admin/salary-payments?month=2026-05

**Natija:** Har oyda kim qancha oladi — aniq hisob.

---

### F.2 — Hisobotlar (Reports Dashboard)

**Nima:** Umumiy biznes hisobotlari — bir sahifada.

**Nima qo'shiladi:**
- **Moliya tab:** Oylik tushum, supplier qarzlar, mijoz qarzlar, xarajatlar, sof foyda
- **Sklad tab:** Qurilma turi bo'yicha qoldiq, harakatlar grafigi, eng ko'p chiqarilgan tur
- **Xodim tab:** Har o'rnatuvchining o'rnatishlari soni, yig'gan puli, vozvratlar, samaradorlik
- **Mijoz tab:** Faol shartnomalar, ijara vs sotuv, LTV, eng ko'p qarzdor
- Sana oralig'i filter
- Excel/PDF eksport tugmasi

**Backend kerak:**
- GET /api/v1/admin/reports/finance?from=2026-01-01&to=2026-05-31
- GET /api/v1/admin/reports/warehouse
- GET /api/v1/admin/reports/employees
- GET /api/v1/admin/reports/clients

**Natija:** Direktor bir sahifada butun biznesni ko'radi.

---

### F.3 — Audit Log

**Nima:** Barcha harakatlar tarixi. Kim, qachon, nima qildi.
Backend allaqachon mavjud — faqat admin panelda UI kerak.

**Nima qo'shiladi:**
- Jadval: sana/vaqt, foydalanuvchi, rol, harakat, modul, eski qiymat -> yangi qiymat
- Filter: modul, foydalanuvchi, sana oralig'i, harakat turi
- Qidiruv
- IP manzil, qurilma turi (mobil/web)
- Faqat ko'rish — hech narsa o'chirilmaydi

**Backend kerak:**
- Mavjud AuditLog entity + service to'liq ishlaydi
- Faqat admin controller qo'shish: GET /api/v1/admin/audit-logs

**Natija:** Hech narsa yashirinmaydi. Tizimda nima bo'lyapti — hammasi ko'rinadi.

---

## Yakuniy Xulosa

| Modul | Sahifalar | Backend holat | Yangi entity |
|-------|-----------|---------------|--------------|
| A. Qurilmalar | 3 ta (Types, Batches, Xodim skladi) | Qisman mavjud | DeviceType, DeviceBatch, EmployeeStock |
| B. Sklad | 1 ta (Chiqarish/Tasdiqlash) | Qisman mavjud | DeviceTransfer |
| C. Shartnomalar | 3 ta (Ro'yxat, Yaratish, Detail) | Yo'q | Contract, ContractDevice |
| D. O'rnatish/Vozvrat | 2 ta (Installations, Returns) | Yo'q | Installation, Return |
| E. Moliya | 3 ta (To'lovlar, Kassir, Supplier) | Yo'q (admin uchun) | MonthlyPayment, EmployeeCollection, AdminSupplier |
| F. Hisobot/Nazorat | 3 ta (Ish haqi, Reports, Audit) | Audit mavjud | SalaryPayment |
| **JAMI** | **15 sahifa** | | **~12 yangi entity** |

## Bajarish Tartibi (Tavsiya)

| Bosqich | Sahifalar | Sabab |
|---------|-----------|-------|
| 1 | A.1, A.2, A.3 | Qurilma infra — hamma narsa shunga bog'liq |
| 2 | B.1 | Sklad chiqarish — shartnomadan oldin device tayyor bo'lishi kerak |
| 3 | C.1, C.2, C.3 | Shartnomalar — asosiy biznes jarayon |
| 4 | D.1, D.2 | O'rnatish va vozvrat — shartnomaga bog'liq |
| 5 | E.1, E.2, E.3 | Moliya — shartnoma + o'rnatishdan keyin |
| 6 | F.1, F.2, F.3 | Hisobot — hamma data yig'ilgandan keyin |
