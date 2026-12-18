# Лаб 16 — Тест дизайны хүснэгт (Хэсэг 1)

Тест БИЧИХЭЭС ӨМНӨ энэ хүснэгтийг бөглө. Спецификаци — TicketPricing.java-гийн Javadoc.

## 1. Equivalence partitioning — ангиуд

basePrice(age)-ийн оролтын огторгуйг ангиудад хуваа (эхний хоёрыг жишээ болгож бөглөв):

| № | Анги | Муж | Хүлээгдэх үр дүн |
|---|------|-----|------------------|
| E1 | Хүчингүй доод | age < 0 | IllegalArgumentException |
| E2 | Багачууд | 0 <= age <= 5 | 0 |
| E3 | Хүүхэд |  6 <= age <= 17  | 5000 |
| E4 | Том хүн | 18 <= age <= 64  | 10000 |
| E5 | Ахмад | 65 <= age <= 120  | 4000 |
| E6 | Хүчингүй дээд | age > 120    | IllegalArgumentException  |

finalPrice-ийн нэмэлт хэмжигдэхүүнүүд (weekend, groupSize) мөн адил:

| № | Анги | Муж/утга | Хүлээгдэх нөлөө |
|---|------|----------|-----------------|
| F1 | Ажлын өдөр  | weekend = false| Нэмэгдэлгүй (суурь үнэ хэвээр)|
| F2 | Амралтын өдөр | weekend = true | Суурь үнэ дээр +20% |
| F3 | Хүчингүй бүлэг | groupSize < 1 | IllegalArgumentException |
| F4 | Жижиг бүлэг | 1 <= groupSize <= 9 | Хөнгөлөлтгүй |
| F5 | Том бүлэг | groupSize >= 10 | Нэмэгдлийн дараах үнээс −15% |


## 2. Boundary value analysis — зааг утгууд

Анги бүрийн ЗААГ ба түүний хоёр талын утгуудыг жагсаа (жишээ: E1/E2-ийн зааг = -1, 0):

| Зааг | Тестлэх утгууд | Яагаад |
|------|----------------|--------|
| -1 / 0 | -1, 0 | Хүчингүй/багачуудын зааг |
| 5 / 6| 5,6  | Багачууд/хүүхдийн зааг (0₮ → 5000₮) |
| 17 / 18 | 17, 18 | Хүүхэд/том хүний зааг (5000₮ → 10000₮) |
| 64 / 65 | 64, 65 | Том хүн/ахмадын зааг (10000₮ → 4000₮) |
| 120 / 121 | 120, 121 | Ахмад/хүчингүй дээд зааг (4000₮ → exception) |
| groupSize 0 / 1 | 0, 1 | Хүчингүй/жижиг бүлгийн зааг (exception → хүчинтэй) |
| groupSize 9 / 10 | 9, 10 | Хөнгөлөлтгүй/хөнгөлөлттэй зааг (−15% эхэлнэ) |
| weekend false / true | false, true | Нэмэгдэлгүй/+20% (boolean-ийн хоёр утга) |


## 3. Тестийн төлөвлөгөө

Мөр бүр нэг JUnit тест болно:

| ID | Дуудлага | Хүлээгдэх үр дүн | EP/BVA эх |
|----|----------|------------------|-----------|
| T1 | basePrice(-1) | IllegalArgumentException | E1 |
| T2 | basePrice(0) | 0 | E2 зааг |
| T3 | basePrice(5) | 0 | E2 / BVA 5/6 |
| T4 | basePrice(6) | 5000 | E3 / BVA 5/6 |
| T5 | basePrice(17) | 5000 | E3 / BVA 17/18 |
| T6 | basePrice(18) | 10000 | E4 / BVA 17/18 |
| T7 | basePrice(64) | 10000 | E4 / BVA 64/65 |
| T8 | basePrice(65) | 4000 | E5 / BVA 64/65 |
| T9 | basePrice(120) | 4000 | E5 / BVA 120/121 |
| T10 | basePrice(121) | IllegalArgumentException | E6 / BVA 120/121 |
| T11 | finalPrice(30, false, 1) | 10000 | F1, F4 / BVA groupSize 0/1 |
| T12 | finalPrice(30, true, 1) | 12000 (10000 + 20%) | F2 / BVA weekend false/true |
| T13 | finalPrice(30, false, 0) | IllegalArgumentException | F3 / BVA groupSize 0/1 |
| T14 | finalPrice(30, false, 9) | 10000 | F4 / BVA groupSize 9/10 |
| T15 | finalPrice(30, false, 10) | 8500 (10000 − 15%) | F5 / BVA groupSize 9/10 |
| T16 | finalPrice(30, true, 10) | 10200 (12000 − 15%) | F2 + F5 (нэмэгдлийн дараа хөнгөлөлт) |
| T17 | finalPrice(12, true, 1) | 6000 (5000 + 20%) | E3 + F2 |
| T18 | finalPrice(70, true, 1) | 4800 (4000 + 20%) | E5 + F2 |
| T19 | finalPrice(3, true, 10) | 0 (үнэгүй хэвээр) | E2 + F2 + F5 |
| T20 | finalPrice(121, false, 1) | IllegalArgumentException | E6 (finalPrice basePrice-аар дамжина) |

АНХААР: хүлээгдэх үр дүнг СПЕЦИФИКАЦИАС тооц — кодоос БИШ!
Код спецификациас зөрвөл тест улаан гарна — энэ бол алдаа олдлоо гэсэн үг (Лаб 14-ийн сургамж).
