# Huly Backlog Yaratish Prompt

Quyidagi promptni deepspace_mcp papkada yangi Claude Code sessionga paste qiling.

---

Huly MCP orqali BIZNEX FEATURES projectga 15 ta issue yarat. Hammasi o'zbek tilida bo'lsin. Hammasini Khasan ga assign qil (list_employees qilib ID sini ol).

Har bir issue uchun quyidagi formatda description yoz:

```
## Kontekst
[Biznes jarayoni tushuntirish — bu sahifa nima muammoni hal qiladi]

## Hozirgi holat
[Hozir tizimda nima bor/yo'q]

## Nima qo'shiladi
[Batafsil funksional talablar]

## Backend ishlar
[Entity, API endpoint-lar]

## Kutilgan natija
[Tayyor bo'lganda nima ishlashi kerak]

## Sprint: [raqam] | Muddat: [sana]
```

Priority darajalari: Urgent, High, Medium, Low

---

## ISSUE 1: Qurilma Turlari (Device Types)
**Sprint:** 1 | **Muddat:** 26-may — 8-iyun | **Priority:** Urgent

**Description:**

## Kontekst
Biznex kompaniyasi restoranlarga POS qurilmalarini (monoblok, printer, router, scanner) ijaraga beradi yoki sotadi. Qurilmalar har xil turda bo'ladi va vaqt o'tishi bilan yangi turlar qo'shilishi mumkin (masalan, kassa apparati, UPS, planshet). Hozir qurilma turlari kodda qattiq yozilgan (hardcoded) — yangi tur qo'shish uchun dasturchiga murojaat qilish kerak. Bu sahifa orqali admin o'zi yangi qurilma turlarini qo'sha oladi.

## Hozirgi holat
- Qurilma turlari kodda qattiq yozilgan
- Yangi tur qo'shish uchun kod o'zgartirish kerak
- Admin panel Devices Warehouse sahifasi mavjud, lekin turlarni boshqarish yo'q

## Nima qo'shiladi
- Qurilma turlari ro'yxati jadval: nomi, ikonkasi, tavsifi, shu turdagi qurilmalar soni
- "Yangi tur qo'shish" tugmasi va modal oyna: nomi, ikonka tanlash, tavsif, default rasm yuklash
- Tahrirlash modal: mavjud turni o'zgartirish
- O'chirish: soft delete (bazadan o'chirilmaydi, faqat yashiriladi)
- Qidiruv: tur nomi bo'yicha
- Har tur kartasida statistika: nechta qurilma bor, nechta skladda, nechta ijarada

## Backend ishlar
- DeviceType entity yaratish: id, name, icon, description, defaultImage, isActive, createdAt, updatedAt
- API endpoint-lar:
  - GET /api/v1/admin/device-types — ro'yxat (pagination, search)
  - POST /api/v1/admin/device-types — yangi tur qo'shish
  - PUT /api/v1/admin/device-types/{id} — tahrirlash
  - DELETE /api/v1/admin/device-types/{id} — soft delete
- Liquibase migration: device_types jadvali

## Kutilgan natija
Admin o'zi "Kassa apparati" degan yangi tur qo'sha oladi, ikonka va tavsif beradi. Keyinchalik bu tur sklad, shartnoma va boshqa joylarda tanlash uchun chiqadi.

## Sprint: 1 | Muddat: 26-may — 8-iyun

---

## ISSUE 2: Qurilma Partiyalari (Device Batches)
**Sprint:** 1 | **Muddat:** 26-may — 8-iyun | **Priority:** Urgent

**Description:**

## Kontekst
Biznex qurilmalarni turli yetkazib beruvchilardan (supplier) partiya-partiya sotib oladi. Masalan, bugun 50 ta monoblok 200$ dan, ertaga yana 30 ta 220$ dan kelishi mumkin. Hozir faqat "qurilma qo'shish" bor — qachon, kimdan, qancha narxda kelgani saqlanmaydi. Bu sahifa orqali har bir partiya alohida qayd qilinadi va narx tarixi saqlanadi.

## Hozirgi holat
- Qurilma qo'shilganda faqat dona soni kiritiladi
- Partiya tushunchasi yo'q — qachon, kimdan kelgani noma'lum
- Narx tarixi yo'q — bir xil qurilma turli narxda kelgan bo'lsa, farqlanmaydi
- Supplier bilan bog'lanish yo'q

## Nima qo'shiladi
- Partiyalar ro'yxati jadval: sana, supplier nomi, qurilma turi, soni, dona narxi, umumiy summa, holat (yangi/eski), qadoq
- "Yangi partiya qo'shish" modal:
  - Supplier tanlash (dropdown)
  - Qurilma turi tanlash (Device Types dan)
  - Soni, dona narxi
  - Kelgan sana
  - Holat: yangi qadoqli / yangi qadoqsiz / eski yaxshi / eski yomon
  - Qadoq holati
  - Izoh
- Partiya detail sahifasi: ushbu partiyadan kelgan qurilmalar hozir qayerda (skladda, o'rnatuvchida, mijozda)
- Filter: supplier bo'yicha, qurilma turi bo'yicha, sana oralig'i
- Statistika: jami partiyalar, umumiy summa, o'rtacha dona narx

## Backend ishlar
- DeviceBatch entity: id, deviceTypeId, supplierId, quantity, unitPrice, totalPrice, receivedDate, condition (NEW_PACKED/NEW_UNPACKED/USED_GOOD/USED_BAD), packagingStatus, notes, createdAt
- API endpoint-lar:
  - GET /api/v1/admin/device-batches — ro'yxat (pagination, filter)
  - POST /api/v1/admin/device-batches — yangi partiya
  - GET /api/v1/admin/device-batches/{id} — detail (qurilmalar holati bilan)
- Liquibase migration: device_batches jadvali

## Kutilgan natija
"10-mayda Alimax kompaniyasidan 50 ta monoblok keldi, donasi 200$, jami 10,000$" — aniq qayd qilinadi. Keyinchalik bu partiyadan nechta sotilgan, nechta skladda — kuzatib borish mumkin.

## Sprint: 1 | Muddat: 26-may — 8-iyun

---

## ISSUE 3: Xodim Skladi (O'rnatuvchi Shaxsiy Ombori)
**Sprint:** 1 | **Muddat:** 26-may — 8-iyun | **Priority:** Urgent

**Description:**

## Kontekst
Biznex-da o'rnatuvchi xodimlar bor — ular mijoz restoraniga borib qurilmalarni o'rnatadi. O'rnatish uchun markaziy ombordan qurilma oladi va o'zi bilan olib ketadi. Shu paytdan boshlab qurilma "o'rnatuvchining qo'lida" bo'ladi. Hozir bu kuzatilmaydi — kimning qo'lida nechta qurilma bor, noma'lum. Bu sahifa har o'rnatuvchining shaxsiy omborini ko'rsatadi.

## Hozirgi holat
- Faqat markaziy sklad mavjud (Devices Warehouse sahifasi)
- Qurilma ombordan chiqarilgandan keyin kuzatilmaydi
- Kimning qo'lida nechta qurilma bor — hech kim bilmaydi
- O'rnatuvchi 5 ta olib, 3 ta o'rnatib, 2 tasini "yo'qotishi" mumkin — nazorat yo'q

## Nima qo'shiladi
- Barcha o'rnatuvchilar ro'yxati: ism, qo'lidagi qurilmalar soni, transit (yo'ldagi), o'rnatilgan
- O'rnatuvchini bosish — uning shaxsiy skladi:
  - Qurilmalar ro'yxati: tur, holat (qo'lda/transit/o'rnatilgan), qachon olgan, qaysi partiyadan
  - TRANSIT qurilmalar — hali tasdiqlanmagan, markaziy ombordan yo'lda kelayotgan
  - O'rnatilgan qurilmalar — qaysi mijozga, qachon
- Statistika kartalar: jami qo'lda, transit, o'rnatilgan, qaytarilgan
- Tarix: shu xodim bo'yicha barcha harakatlar (oldi, o'rnatdi, qaytardi)

## Backend ishlar
- EmployeeStock entity: id, employeeId, deviceId, batchId, status (IN_HAND/TRANSIT/INSTALLED/RETURNED), receivedDate, installedDate, returnedDate
- API endpoint-lar:
  - GET /api/v1/admin/employee-stock/summary — barcha xodimlar umumiy (jadval uchun)
  - GET /api/v1/admin/employee-stock?employeeId=xxx — bitta xodimning skladi
  - GET /api/v1/admin/employee-stock/{employeeId}/history — harakatlar tarixi
- Liquibase migration: employee_stock jadvali

## Kutilgan natija
"Akmalda hozir 5 ta monoblok va 2 ta printer bor. 2 ta monoblok transitda — hali qabul qilmagan. O'tgan hafta 3 ta monoblokni mijozlarga o'rnatgan." — barchasi aniq ko'rinadi.

## Sprint: 1 | Muddat: 26-may — 8-iyun

---

## ISSUE 4: Sklad Chiqarish va Tasdiqlash
**Sprint:** 1 | **Muddat:** 26-may — 8-iyun | **Priority:** Urgent

**Description:**

## Kontekst
Biznex-da eng katta suiste'mol xavfi — qurilma markaziy ombordan chiqarilganda. Ombor xodimi "10 ta monoblok chiqardim" deydi, lekin aslida 8 ta bergan bo'lishi mumkin. Buning oldini olish uchun "4-ko'zlar prinsipi" kerak: ombor xodimi chiqaradi, o'rnatuvchi qabul qilganini tasdiqlaydi. Ikkalasi mos kelmaguncha qurilma "TRANSIT" (yo'lda) holatda turadi.

## Hozirgi holat
- Devices Warehouse sahifasida oddiy transaction bor
- Lekin "4-ko'zlar" prinsipi yo'q — bir kishi chiqaradi va tamom
- TRANSIT holat yo'q — chiqarilgan qurilma darhol xodim hisobiga o'tadi
- Tasdiqlash jarayoni yo'q
- Ombor xodimi va o'rnatuvchi orasida nazorat yo'q

## Nima qo'shiladi
- 3 ta tab:
  1. **Yangi chiqarish** — forma: qaysi o'rnatuvchiga, qaysi qurilmalar (tur, soni), izoh
  2. **Transit** — tasdiq kutayotgan chiqarishlar ro'yxati (sariq status). 24 soatdan oshsa — qizil alert
  3. **Bajarildi** — tasdiqlangan chiqarishlar tarixi
- Chiqarish jarayoni:
  1. Ombor xodimi "Chiqarish" tugmasini bosadi
  2. O'rnatuvchi va qurilmalarni tanlaydi
  3. Qurilmalar TRANSIT statusga o'tadi
  4. O'rnatuvchi mobil ilovada "Qabul qildim" bosadi
  5. Status CONFIRMED ga o'tadi, qurilmalar xodim skladiga tushadi
- Agar 24 soat ichida tasdiqlanmasa — admin ga ogohlantirish
- Rad etish imkoniyati — o'rnatuvchi "Men olmadim" deyishi mumkin

## Backend ishlar
- DeviceTransfer entity: id, fromWarehouseId, toEmployeeId, devices[] (deviceId, quantity, type), status (TRANSIT/CONFIRMED/REJECTED), createdBy, confirmedAt, confirmedBy, rejectedReason, notes, createdAt
- API endpoint-lar:
  - POST /api/v1/admin/device-transfers — yangi chiqarish (ombor xodimi)
  - GET /api/v1/admin/device-transfers?status=TRANSIT — transitdagilar
  - GET /api/v1/admin/device-transfers — hammasi (pagination, filter)
  - PUT /api/v1/admin/device-transfers/{id}/confirm — tasdiqlash (o'rnatuvchi)
  - PUT /api/v1/admin/device-transfers/{id}/reject — rad etish
- Liquibase migration: device_transfers jadvali
- Scheduled job: 24 soatlik transit timeout alert

## Kutilgan natija
Ombor xodimi 5 ta monoblokni Akmalga chiqaradi. Tizimda "TRANSIT" deb ko'rinadi. Akmal mobilda "Qabul qildim, 5 ta" deydi — status "Tasdiqlandi" ga o'tadi. Agar Akmal 24 soat ichida tasdiqlamasa — admin ga ogohlantirish keladi.

## Sprint: 1 | Muddat: 26-may — 8-iyun

---

## ISSUE 5: Shartnomalar Ro'yxati
**Sprint:** 2 | **Muddat:** 9-iyun — 22-iyun | **Priority:** Urgent

**Description:**

## Kontekst
Biznex mijoz restoraniga qurilma berishi uchun shartnoma tuziladi. Shartnomada yoziladi: qaysi mijoz, qaysi filial, nechta qurilma, ijara yoki sotuv, oylik to'lov qancha. Hozir shartnomalar Excel-da yuritiladi — qidiruv qiyin, tarix yo'q, nazorat zaif. Bu sahifa barcha shartnomalarni bitta joyda ko'rsatadi.

## Hozirgi holat
- Shartnoma tushunchasi tizimda umuman yo'q
- Hamma narsa Excel/Google Sheets da
- Qidiruv va filter yo'q
- Shartnoma statusi (faol/yopilgan) kuzatilmaydi

## Nima qo'shiladi
- Shartnomalar jadvali: raqam, mijoz nomi, filial, sana, turi (ijara/sotuv), qurilmalar soni, oylik summa, status
- Status badge ranglari: Yangi (ko'k), Tasdiqlangan (sariq), Faol (yashil), Yopilgan (kulrang)
- Filter:
  - Mijoz bo'yicha
  - Tur bo'yicha (ijara/sotuv)
  - Status bo'yicha (faol/yopilgan/barchasi)
  - Sana oralig'i
- Qidiruv: shartnoma raqami yoki mijoz nomi bo'yicha
- "Yangi shartnoma" tugmasi — C.2 sahifasiga yo'naltiradi
- Jadval qatorini bosish — C.3 sahifasiga yo'naltiradi (detail)
- Statistika: jami shartnomalar, faol, yopilgan, oylik umumiy tushum

## Backend ishlar
- Contract entity: id, number (unique, auto-generate: BNX-2026-0001), clientId, branchId, type (RENTAL/SALE), status (NEW/CONFIRMED/ACTIVE/CLOSED), monthlyPayment, totalAmount, discount, travelCost, installationFee, startDate, endDate, assignedInstallerId, description, notes, createdBy, confirmedBy, createdAt, updatedAt
- ContractDevice entity: id, contractId, deviceTypeId, quantity, condition (NEW/USED), unitPrice
- API endpoint-lar:
  - GET /api/v1/admin/contracts — ro'yxat (pagination, filter, search)
- Liquibase migration: contracts, contract_devices jadvallar

## Kutilgan natija
Admin barcha shartnomalarni bitta sahifada ko'radi. "Oq Saroy" deb qidirsa — shu mijozning barcha shartnomalari chiqadi. "Faqat qarzdorlar" deb filtr qilsa — to'lovda muammosi borlar ko'rinadi.

## Sprint: 2 | Muddat: 9-iyun — 22-iyun

---

## ISSUE 6: Shartnoma Yaratish
**Sprint:** 2 | **Muddat:** 9-iyun — 22-iyun | **Priority:** Urgent

**Description:**

## Kontekst
Sotuv manageri yangi mijoz bilan kelishganda shartnoma yaratadi. Shartnomada: qaysi mijoz, qaysi filialga, nechta va qanday qurilma, ijara yoki sotuv, oylik to'lov, o'rnatish sanasi va biriktirilgan o'rnatuvchi ko'rsatiladi. Bu muhim jarayon — chunki shartnomaga asoslanib qurilma chiqariladi, o'rnatish vazifasi yaratiladi va to'lov boshlanadi.

## Hozirgi holat
- Tizimda shartnoma yaratish imkoniyati yo'q
- Hamma narsa qo'lda Excel-da yoziladi

## Nima qo'shiladi
- Step-by-step wizard (6 qadam):
  1. **Mijoz tanlash** — mavjud mijozlar dropdown + filial tanlash
  2. **Shartnoma turi** — ijara yoki sotuv. Sana. Raqam avtomatik (BNX-2026-0001)
  3. **Qurilmalar** — jadval: qurilma turi (dropdown), soni, holat (yangi/eski), dona narxi. Bir nechta qator qo'shish mumkin (masalan: 3 ta monoblok + 2 ta printer)
  4. **Moliya** — yo'l xarajati, o'rnatish to'lovi (faqat manager/admin kirita oladi), chegirma (%), oylik to'lov (ijara uchun), umumiy summa (sotuv uchun)
  5. **O'rnatuvchi** — o'rnatuvchi xodim tanlash (dropdown), o'rnatish sanasi va vaqti
  6. **Tasdiq** — barcha ma'lumotlarni ko'rib chiqish, "Yaratish" tugmasi
- Yaratilgan shartnoma "Yangi" statusda bo'ladi
- Manager yoki admin "Tasdiqlash" qilishi kerak — shundan keyin o'rnatuvchiga vazifa tushadi
- Validatsiya: majburiy maydonlar, qurilma soni > 0, summa > 0

## Backend ishlar
- POST /api/v1/admin/contracts — shartnoma yaratish (nested: contract + contract_devices)
- Unique raqam generatsiya: BNX-{yil}-{tartib_raqam} formati
- PUT /api/v1/admin/contracts/{id}/confirm — tasdiqlash (faqat manager/admin)
- Validatsiya: manager/admin roli tekshiruvi, majburiy maydonlar

## Kutilgan natija
Sotuv manageri 6 qadamda shartnoma yaratadi: "Oq Saroy restorani, Chilonzor filiali, 3 ta monoblok + 2 ta printer, ijara, oyiga 500$, o'rnatuvchi Akmal, 15-iyun." Manager tasdiqlaydi — Akmalga vazifa tushadi.

## Sprint: 2 | Muddat: 9-iyun — 22-iyun

---

## ISSUE 7: Shartnoma Detail
**Sprint:** 2 | **Muddat:** 9-iyun — 22-iyun | **Priority:** Urgent

**Description:**

## Kontekst
Shartnomalar ro'yxatidan bitta shartnomani bosganingizda — uning to'liq ma'lumoti ochiladi. Bu yerda shartnomaga oid hamma narsa ko'rinadi: qurilmalar, to'lovlar tarixi, o'rnatish holati, tarix. Shuningdek ijaradan sotuvga o'tish va shartnomani yopish ham shu yerda.

## Hozirgi holat
- Shartnoma tushunchasi tizimda yo'q

## Nima qo'shiladi
- Shartnoma umumiy ma'lumot kartasi: raqam, mijoz, filial, tur, status, boshlanish/tugash sanasi, oylik summa
- 4 ta tab:
  1. **Qurilmalar** — shartnomaga biriktirilgan qurilmalar jadvali: tur, soni, holat, narx
  2. **To'lovlar** — oylik to'lovlar tarixi: oy, kutilgan summa, to'langan, qarz, to'lov usuli, sana. Yangi to'lov qo'shish tugmasi
  3. **O'rnatish** — o'rnatish ma'lumoti: o'rnatuvchi, sana, GPS xaritada, foto galeriya, mijoz imzosi, status
  4. **Tarix** — audit log: barcha status o'zgarishlar, kim qachon nima qildi
- "Ijaradan sotuvga o'tish" tugmasi — eski shartnoma yopiladi, yangi sotuv shartnomasi yaratiladi, o'zaro havola qo'yiladi
- "Shartnomani yopish" tugmasi — sabab kiritish majburiy
- Status o'zgarish tarixi

## Backend ishlar
- GET /api/v1/admin/contracts/{id} — to'liq ma'lumot
- GET /api/v1/admin/contracts/{id}/payments — to'lovlar
- GET /api/v1/admin/contracts/{id}/installations — o'rnatish
- GET /api/v1/admin/contracts/{id}/history — audit tarix
- PUT /api/v1/admin/contracts/{id}/convert-to-sale — ijaradan sotuvga
- PUT /api/v1/admin/contracts/{id}/close — yopish (reason majburiy)

## Kutilgan natija
Admin shartnomani ochadi — barcha ma'lumot bitta sahifada: qurilmalar, to'lovlar, o'rnatish holati. "Oq Saroy 3 oy qarzdor" — darhol ko'rinadi. "Ijaradan sotuvga o'tmoqchi" — bitta tugma bilan.

## Sprint: 2 | Muddat: 9-iyun — 22-iyun

---

## ISSUE 8: O'rnatishlar (Installations)
**Sprint:** 3 | **Muddat:** 23-iyun — 6-iyul | **Priority:** High

**Description:**

## Kontekst
Shartnoma tasdiqlangandan keyin o'rnatuvchi xodimga vazifa tushadi: "Shu manzilga bor, shu qurilmalarni o'rnat." O'rnatuvchi mobil ilovadan vazifani ko'radi, manzilga boradi, o'rnatadi, foto oladi, mijoz imzolaydi. Bu sahifa admin panelda barcha o'rnatishlarni ko'rsatadi — kim qayerda, nima holatda, tasdiqlanganmi.

## Hozirgi holat
- O'rnatish jarayoni tizimda umuman yo'q
- Qo'lda telefon orqali muvofiqlashtirish
- O'rnatuvchi borgan-bormaganini tekshirib bo'lmaydi
- Hech qanday dalil yo'q (foto, GPS, imzo)

## Nima qo'shiladi
- O'rnatishlar jadvali: shartnoma raqami, mijoz, manzil, o'rnatuvchi, sana, qurilmalar, status
- Status filter: Yangi (vazifa berildi), Yo'lda (o'rnatuvchi ketdi), Bajarildi (tasdiq kutmoqda), Tasdiqlandi, Rad etildi
- Jadval qatorini bosish — detail modal:
  - GPS koordinata xaritada (o'rnatuvchi haqiqatan shu manzilga borganmi)
  - Foto galeriya (o'rnatilgan qurilmalar rasmi)
  - Mijoz imzosi (mobil ekranda imzolagan)
  - Qurilmalar ro'yxati (nima o'rnatildi)
  - Vaqt: qachon boshladi, qachon tugatdi
- "Tasdiqlash" tugmasi — manager/admin bosadi
- "Rad etish" tugmasi — sabab kiritish bilan
- Statistika: bugungi o'rnatishlar, bu hafta, bu oy, o'rtacha vaqt

## Backend ishlar
- Installation entity: id, contractId, installerId, status (NEW/IN_PROGRESS/COMPLETED/CONFIRMED/REJECTED), gpsLatitude, gpsLongitude, photos[], clientSignature, startedAt, completedAt, confirmedAt, confirmedBy, rejectedReason, devices[], notes, createdAt
- API endpoint-lar:
  - GET /api/v1/admin/installations — ro'yxat (pagination, filter by status)
  - GET /api/v1/admin/installations/{id} — detail
  - PUT /api/v1/admin/installations/{id}/confirm — tasdiqlash
  - PUT /api/v1/admin/installations/{id}/reject — rad etish (reason majburiy)
- Liquibase migration: installations jadvali

## Kutilgan natija
Manager sahifani ochadi — bugun 5 ta o'rnatish bor. 3 tasi bajarilgan, tasdiq kutmoqda. Birini ochadi — xaritada manzil to'g'ri, fotolar bor, mijoz imzolagan. "Tasdiqlash" bosadi. Agar GPS manzildan uzoq bo'lsa — shubhali deb belgilaydi.

## Sprint: 3 | Muddat: 23-iyun — 6-iyul

---

## ISSUE 9: Vozvratlar (Returns)
**Sprint:** 3 | **Muddat:** 23-iyun — 6-iyul | **Priority:** High

**Description:**

## Kontekst
Ba'zan mijoz qurilmani qaytaradi — ijara muddati tugadi, restoran yopildi, yoki qurilma almashtirilmoqda. Vozvrat jarayoni nazorat ostida bo'lishi kerak: nechta qurilma qaytdi, qanday holatda (yaxshi/buzilgan), sababi nima, kimga qaytarildi (markaziy sklad yoki o'rnatuvchi). Hozir bu qo'lda yoziladi, nazorat yo'q.

## Hozirgi holat
- Vozvrat jarayoni tizimda yo'q
- Qo'lda qayd qilinadi, ko'pincha yozilmaydi
- Qaytarilgan qurilma qayerga ketdi — noma'lum
- Vozvrat sababi yozilmaydi

## Nima qo'shiladi
- Vozvratlar jadvali: shartnoma raqami, mijoz, sana, qurilmalar (tur, soni), sabab, status
- "Yangi vozvrat" tugmasi va modal:
  - Shartnoma tanlash (dropdown — faqat faol shartnomalar)
  - Qurilmalar: turi, soni, holati (yaxshi/buzilgan/ishlamaydi)
  - Sabab — majburiy matn (nima uchun qaytarilmoqda)
  - Qaytarish summasi (agar bo'lsa — masalan, ortiqcha to'langan pul)
  - Qaytarish yo'nalishi: markaziy skladga yoki o'rnatuvchi skladiga
- Vozvrat tasdiqlash — admin/manager
- Tasdiqlangandan keyin qurilma avtomatik tanlangan skladga qaytadi
- Filter: sana, mijoz, status

## Backend ishlar
- Return entity: id, contractId, devices[] (deviceTypeId, quantity, condition), reason (majburiy), returnAmount, status (NEW/CONFIRMED/REJECTED), returnDestination (WAREHOUSE/EMPLOYEE), returnedToId, createdBy, confirmedBy, createdAt
- API endpoint-lar:
  - GET /api/v1/admin/returns — ro'yxat (pagination, filter)
  - POST /api/v1/admin/returns — yangi vozvrat
  - PUT /api/v1/admin/returns/{id}/confirm — tasdiqlash
  - PUT /api/v1/admin/returns/{id}/reject — rad etish
- Liquibase migration: returns jadvali
- Tasdiqlashda avtomatik: qurilmalarni tanlangan skladga qaytarish (warehouse_stock yoki employee_stock update)

## Kutilgan natija
"Oq Saroy 2 ta monoblokni qaytarmoqda — restoran yopildi. Holati yaxshi. Markaziy skladga qaytarilsin." — Admin tasdiqlaydi, qurilmalar avtomatik skladga qaytadi.

## Sprint: 3 | Muddat: 23-iyun — 6-iyul

---

## ISSUE 10: Mijoz To'lovlari va Qarzdorlar
**Sprint:** 4 | **Muddat:** 7-iyul — 20-iyul | **Priority:** Medium

**Description:**

## Kontekst
Ijara shartnomasidagi mijozlar har oy to'lov qiladi. Masalan, "Oq Saroy" oyiga 500$ to'laydi. Ba'zi mijozlar vaqtida to'laydi, ba'zilari kechiktiradi. Buxgalter har oy qaysi mijoz to'lagan, qaysi biri qarzdor — bilishi kerak. Hozir bu Excel-da yuritiladi, esdan chiqishi mumkin, nazorat zaif.

## Hozirgi holat
- Mijoz to'lovlari tizimda kuzatilmaydi
- Excel-da qo'lda yoziladi
- Qarzdorlar ro'yxati yo'q
- Eslatma tizimi yo'q

## Nima qo'shiladi
- To'lovlar jadvali: mijoz, shartnoma, oylik summa, shu oydagi to'lov, qarz qoldig'i, oxirgi to'lov sanasi, status
- Status: To'langan (yashil), Qisman to'langan (sariq), Qarzdor (qizil), Muddati kelmagan (kulrang)
- Filter: faqat qarzdorlar, faqat to'laganlar, barchasi
- Mijozni bosish — to'lovlar tarixi: oy-oy ro'yxat (kutilgan summa, to'langan, qarz, to'lov usuli, sana, kim qabul qildi)
- "To'lov qo'shish" modal: summa, to'lov usuli (naqd/o'tkazma/karta), sana, izoh
- "Eslatma yuborish" tugmasi — qarzdor mijozga SMS yoki push
- Statistika kartalar: oylik kutilgan tushum, yig'ilgan summa, yig'ilmagan, qarzdorlar soni
- Tizim har oy boshida avtomatik "to'lash kerak" yozuvini yaratadi

## Backend ishlar
- MonthlyPayment entity: id, contractId, month, expectedAmount, paidAmount, paidDate, paymentMethod (CASH/TRANSFER/CARD), collectedBy, status (PENDING/PARTIAL/PAID/OVERDUE), notes, createdAt
- API endpoint-lar:
  - GET /api/v1/admin/monthly-payments — ro'yxat (pagination, filter by status, month)
  - GET /api/v1/admin/monthly-payments/by-client/{clientId} — mijoz tarixi
  - POST /api/v1/admin/monthly-payments/{id}/record-payment — to'lov qayd qilish
  - GET /api/v1/admin/monthly-payments/statistics — umumiy statistika
- Liquibase migration: monthly_payments jadvali
- Scheduled job: har oy 1-sanada avtomatik PENDING yozuv yaratish

## Kutilgan natija
Buxgalter sahifani ochadi — "Bu oy 45 ta mijozdan 22,500$ kutilmoqda. 18 ta to'lagan (18,000$). 5 ta qarzdor (4,500$)." Qarzdorga bosadi — "Oq Saroy 3 oydan beri to'lamagan, jami 1,500$ qarz." Eslatma yuboradi.

## Sprint: 4 | Muddat: 7-iyul — 20-iyul

---

## ISSUE 11: Kassir Tasdiqlash (Pul Topshirish)
**Sprint:** 4 | **Muddat:** 7-iyul — 20-iyul | **Priority:** Medium

**Description:**

## Kontekst
O'rnatuvchi xodim mijozlardan naqd pul yig'adi (o'rnatish to'lovi, oylik to'lov). Yig'gan pulni kompaniyaga topshirishi kerak. Bu yerda suiste'mol xavfi bor: o'rnatuvchi 500$ yig'ib 400$ topshirishi mumkin. Shuning uchun kassir tasdiqlash kerak: o'rnatuvchi qancha topshirdi, kassir sanab tasdiqlaydi. Tafovut bo'lsa — alarm.

## Hozirgi holat
- O'rnatuvchi yig'gan pul kuzatilmaydi
- Topshirish va tasdiqlash jarayoni yo'q
- Tafovut bo'lsa hech kim bilmaydi
- Nazorat to'liq qo'lda

## Nima qo'shiladi
- Pul topshirish jadvali: o'rnatuvchi, sana, yig'gan summa (tizimda), topshirgan summa, tafovut, status
- Status: Yig'ildi (o'rnatuvchi mobilda qayd qildi), Topshirildi (kompaniyaga olib keldi), Tasdiqlandi (kassir sanab tasdiqladi), Tafovut bor (qizil alert)
- "Tasdiqlash" tugmasi — kassir bosadi, qabul qilgan summani kiritadi
- Tafovut alarm — yig'gan summa != topshirgan summa bo'lsa:
  - Qizil banner: "500$ yig'ilgan, 450$ topshirilgan, 50$ tafovut!"
  - Admin ga notification
- Kunlik yig'ma hisobot: bugun barcha o'rnatuvchilar jami qancha yig'di, qancha topshirdi
- Filter: o'rnatuvchi, sana, status (faqat tafovutlilar)

## Backend ishlar
- EmployeeCollection entity: id, employeeId, date, collectedAmount, submittedAmount, difference, status (COLLECTED/SUBMITTED/CONFIRMED/DISCREPANCY), confirmedBy, confirmedAt, notes, createdAt
- API endpoint-lar:
  - GET /api/v1/admin/employee-collections — ro'yxat (pagination, filter)
  - PUT /api/v1/admin/employee-collections/{id}/confirm — kassir tasdiqlash (submittedAmount kiritadi)
  - GET /api/v1/admin/employee-collections/daily-summary?date=2026-05-11 — kunlik yig'ma
- Liquibase migration: employee_collections jadvali
- Avtomatik tafovut hisoblash: collectedAmount - submittedAmount != 0 bo'lsa DISCREPANCY

## Kutilgan natija
"Akmal bugun 3 ta mijozdan 800$ yig'di. Kechqurun 800$ topshirdi. Kassir sanab tasdiqladi — hamma narsa to'g'ri." Yoki: "Akmal 800$ yig'di, 750$ topshirdi — 50$ tafovut! Admin ga signal ketdi."

## Sprint: 4 | Muddat: 7-iyul — 20-iyul

---

## ISSUE 12: Supplierlar (Yetkazib Beruvchilar)
**Sprint:** 4 | **Muddat:** 7-iyul — 20-iyul | **Priority:** Medium

**Description:**

## Kontekst
Biznex qurilmalarni turli supplierlardan sotib oladi. Har bir supplier bilan hisob-kitob bor: avans beriladi, qoldiq keyinroq to'lanadi, ba'zan muddati bor. Buxgalter qaysi supplierga qancha qarz, qachon to'lash kerak — bilishi kerak. Hozir bu ham Excel-da.

## Hozirgi holat
- Supplier ma'lumotlari tizimda yo'q (admin kontekstda)
- Qarz va to'lov tarixi Excel-da
- Qaysi supplierga qancha qarz — qidirib topish qiyin

## Nima qo'shiladi
- Supplierlar ro'yxati: nomi, kontakt shaxs, telefon, jami qarz qoldig'i, oxirgi yetkazma sanasi
- Supplier detail sahifasi (bosish bilan):
  - Umumiy ma'lumot: nomi, kontakt, telefon, email, manzil, to'lov shartlari
  - **Yetkazilgan partiyalar tab** — bu supplierdan kelgan barcha partiyalar ro'yxati (sana, qurilma turi, soni, summa)
  - **To'lovlar tarixi tab** — to'langan summalar ro'yxati (sana, summa, to'lov usuli, izoh)
  - **Joriy qarz** — jami yetkazilgan summa - jami to'langan summa = qarz
- "Yangi supplier" qo'shish modal
- "To'lov qo'shish" modal: summa, sana, to'lov usuli (naqd/o'tkazma), izoh
- Statistika: jami supplierlar, umumiy qarz, bu oy to'lanishi kerak

## Backend ishlar
- AdminSupplier entity: id, name, contactPerson, phone, email, address, paymentTerms, notes, isActive, createdAt, updatedAt
- AdminSupplierPayment entity: id, supplierId, amount, date, paymentMethod, notes, createdBy, createdAt
- API endpoint-lar:
  - GET /api/v1/admin/suppliers — ro'yxat
  - POST /api/v1/admin/suppliers — yangi
  - PUT /api/v1/admin/suppliers/{id} — tahrirlash
  - GET /api/v1/admin/suppliers/{id} — detail (partiyalar + to'lovlar bilan)
  - POST /api/v1/admin/supplier-payments — to'lov qayd qilish
  - GET /api/v1/admin/supplier-payments?supplierId=xxx — to'lovlar tarixi
- Liquibase migration: admin_suppliers, admin_supplier_payments jadvallar

## Kutilgan natija
"TechSupply kompaniyasidan 5 ta partiya kelgan, jami 15,000$. 10,000$ to'langan, 5,000$ qarz qoldi. Keyingi to'lov muddati 20-iyun." — bir qarashda ko'rinadi.

## Sprint: 4 | Muddat: 7-iyul — 20-iyul

---

## ISSUE 13: Ish Haqi
**Sprint:** 5 | **Muddat:** 21-iyul — 3-avgust | **Priority:** Low

**Description:**

## Kontekst
Biznex xodimlariga oylik maosh to'laydi. Har xodimning bazaviy maoshi bor, ustiga KPI asosida bonus qo'shiladi. Masalan, o'rnatuvchi ko'p o'rnatish qilsa — bonus ko'p. Buxgalter har oy hisoblaydi va to'lovni amalga oshiradi.

## Hozirgi holat
- AdminEmployee entityda baseSalary va monthlyBonus fieldlari mavjud
- Lekin to'lov tarixi yo'q
- Oylik hisoblash tizimi yo'q
- Hamma narsa qo'lda

## Nima qo'shiladi
- Ish haqi jadvali: xodim ismi, roli, bazaviy maosh, bu oygi bonus, jami, to'lov statusi
- Oylik tanlash dropdown (2026-may, 2026-aprel...)
- Hisoblash: bazaviy maosh + KPI bonus (o'rnatuvchilar uchun — nechta o'rnatish, nechta vozvrat)
- "To'lovni tasdiqlash" tugmasi — buxgalter har xodim uchun
- To'lov tarixi — xodimni bosish: oy-oy to'lovlar jadvali
- Statistika: umumiy ish haqi fondi, bu oy jami, to'lanmagan

## Backend ishlar
- SalaryPayment entity: id, employeeId, month, baseSalary, bonus, totalAmount, status (PENDING/PAID), paidDate, paidBy, notes, createdAt
- API endpoint-lar:
  - GET /api/v1/admin/salary-payments?month=2026-05 — shu oy uchun
  - POST /api/v1/admin/salary-payments/generate?month=2026-05 — oylik hisob yaratish (auto)
  - PUT /api/v1/admin/salary-payments/{id}/pay — to'lovni tasdiqlash
- Liquibase migration: salary_payments jadvali

## Kutilgan natija
Buxgalter may oyi ish haqi sahifasini ochadi. 8 ta xodim. Jami fond 12,000$. Akmal: bazaviy 800$ + bonus 200$ (bu oy 15 ta o'rnatish qilgan) = 1,000$. "To'lash" tugmasi bosadi.

## Sprint: 5 | Muddat: 21-iyul — 3-avgust

---

## ISSUE 14: Hisobotlar (Reports Dashboard)
**Sprint:** 5 | **Muddat:** 21-iyul — 3-avgust | **Priority:** Low

**Description:**

## Kontekst
Direktor va admin butun biznesni bir qarashda ko'rishi kerak: qancha tushum, qancha xarajat, sklad holati, xodim samaradorligi. Hozir buni bilish uchun bir necha Excel faylni ochib, qo'lda hisoblash kerak. Bu sahifa bitta dashboard da hamma narsa ko'rinadi.

## Hozirgi holat
- Hisobotlar tizimda yo'q
- Excel-da qo'lda tahlil
- Tez qaror qabul qilish uchun ma'lumot tezkor emas

## Nima qo'shiladi
- 4 ta tab:
  1. **Moliya tab:**
     - Oylik tushum (ijara + sotuv)
     - Supplierga to'lovlar (xarajat)
     - Xodim maoshlari (xarajat)
     - Mijoz qarzlari
     - Sof foyda (tushum - xarajat)
     - Grafik: oylik tushum/xarajat dinamikasi
  2. **Sklad tab:**
     - Qurilma turi bo'yicha qoldiq (monoblok: 45 ta skladda, 120 ta ijarada)
     - Harakatlar grafigi (chiqarish/qaytarish dinamikasi)
     - Eng ko'p chiqarilgan tur
     - Eski/yangi qurilmalar nisbati
  3. **Xodim tab:**
     - Har o'rnatuvchining o'rnatishlari soni
     - Yig'gan puli
     - Vozvratlar soni
     - Samaradorlik reytingi
     - Eng yaxshi/eng yomon o'rnatuvchi
  4. **Mijoz tab:**
     - Faol shartnomalar soni
     - Ijara vs sotuv nisbati
     - Eng ko'p qarzdor mijozlar TOP-10
     - Mijoz LTV (lifetime value)
- Sana oralig'i filter (bu oy, bu chorak, bu yil, custom)
- "Excel eksport" tugmasi — har tab uchun
- "PDF eksport" tugmasi — umumiy hisobot

## Backend ishlar
- API endpoint-lar:
  - GET /api/v1/admin/reports/finance?from=&to= — moliya statistika
  - GET /api/v1/admin/reports/warehouse — sklad statistika
  - GET /api/v1/admin/reports/employees?from=&to= — xodim statistika
  - GET /api/v1/admin/reports/clients — mijoz statistika
  - GET /api/v1/admin/reports/export?type=excel&tab=finance — eksport

## Kutilgan natija
Direktor bir sahifada ko'radi: "Bu oy 22,500$ tushum, 8,000$ xarajat, 14,500$ foyda. Skladda 200 ta qurilma. 5 ta qarzdor mijoz. Eng yaxshi o'rnatuvchi Akmal — 15 ta o'rnatish." Bir tugma bilan Excel-ga chiqaradi.

## Sprint: 5 | Muddat: 21-iyul — 3-avgust

---

## ISSUE 15: Audit Log
**Sprint:** 5 | **Muddat:** 21-iyul — 3-avgust | **Priority:** Low

**Description:**

## Kontekst
Tizimda suiste'molni aniqlash va oldini olish uchun hamma harakat qayd qilinadi: kim, qachon, nima qildi, qaysi yozuvni o'zgartirdi, eski qiymat nima edi, yangi qiymat nima bo'ldi. Bu "qora quti" — hech kim o'chira olmaydi, faqat ko'rish mumkin. Admin shubhali harakatni tezda topishi kerak.

## Hozirgi holat
- Backend da AuditLog entity va service to'liq ishlaydi — har bir harakat yozilmoqda
- Lekin admin panelda bu ma'lumotni ko'rish sahifasi YO'Q
- Ya'ni harakatlar yozilmoqda, lekin hech kim ko'rmayapti

## Nima qo'shiladi
- Audit log jadvali: sana/vaqt, foydalanuvchi ismi, roli, harakat (yaratdi/o'zgartirdi/o'chirdi), modul (sklad/shartnoma/moliya...), tafsilot
- Detail modal (qatorni bosish): eski qiymat -> yangi qiymat, IP manzil, qurilma turi (mobil/web/planshet)
- Filter:
  - Modul bo'yicha (sklad, shartnoma, moliya, qurilma...)
  - Foydalanuvchi bo'yicha
  - Harakat turi bo'yicha (yaratdi/o'zgartirdi/o'chirdi)
  - Sana oralig'i
  - Xavf darajasi (INFO/DANGER)
- Qidiruv: foydalanuvchi ismi, tafsilot matni
- MUHIM: faqat ko'rish rejimi — hech narsa o'chirilmaydi, tahrirlanmaydi

## Backend ishlar
- Mavjud AuditLog entity va AuditLogService to'liq ishlaydi
- Faqat admin controller qo'shish:
  - GET /api/v1/admin/audit-logs — ro'yxat (pagination, filter)
  - GET /api/v1/admin/audit-logs/{id} — detail
- Mavjud fieldlar: tenantId, branchId, userId, userName, userRole, action, details, level, module, entityType, entityId, ipAddress, device

## Kutilgan natija
Admin shubhali holat bo'lsa ochadi: "Akmal kechagi kun 3 marta shartnoma summasini o'zgartirgan — eski: 500$, yangi: 300$." Yoki: "Ombor xodimi tungi 2 da sklad chiqarish qilgan — nima uchun?" Hamma narsa ko'rinadi, hech narsa yashirinmaydi.

## Sprint: 5 | Muddat: 21-iyul — 3-avgust
