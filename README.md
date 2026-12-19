# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

- **Овог нэр:** Д. Алтанбагана (D. Altanbagana)
- **Оюутны код:** b222270827
- **GitHub:** dawkabagana1122-afk
- **Хэлбэр:** ганцаарчилсан, review — self-review

### Орчин (`results/versions.txt`)

```
openjdk version "26.0.1" 2026-04-21
OpenJDK Runtime Environment (build 26.0.1+8-34)
OpenJDK 64-Bit Server VM (build 26.0.1+8-34, mixed mode, sharing)
Apache Maven 3.10.1 (3afd8084b5629f80b97750906a719879ed4cd283)
Maven home: /opt/homebrew/Cellar/maven/3.10.1/libexec
Java version: 27.0.1.1, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk/27.0.1.1/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8, time zone: Asia/Ulaanbaatar
OS name: "mac os x", version: "26.7.3", arch: "aarch64", family: "mac"
```

Локал дээр JDK 26/27 (Homebrew), CI дээр Temurin JDK 17 (`ci.yml`) ажилласан; хоёр орчинд үр дүн ижил.

Кино театрын тасалбарын үнийн логик (`TicketPricing`) — Javadoc нь спецификаци, хэрэгжүүлэлтэд алдаа нуугдсан байсан.

---

## 1. Тест дизайн

[test-design.md](test-design.md) — EP ангиуд (`basePrice`: E1–E6, `finalPrice`: F1–F5), BVA зааг утгууд (-1/0, 5/6, 17/18, 64/65, 120/121, groupSize 0/1, 9/10, weekend false/true), тестийн төлөвлөгөө T1–T20.
Дизайн тестээс ӨМНӨ тусдаа commit-оор орсон (`docs: test design (EP, BVA, тестийн төлөвлөгөө) — кодоос өмнө`, дараа нь `test: ... — 6 тест улаан`).

## 2. Хамгаалагдсан main

Ruleset `protect-main`: PR шаардлагатай (approvals 0), `build` status check, up to date, force push хориглосон, устгахыг хориглосон, bypass хоосон.
`results/direct-push-rejected.txt`:

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## 3. PR #1 — тестүүд алдааг илчилнэ

PR #1: https://github.com/dawkabagana1122-afk/lab16-sqat/pull/1

Спецификациас бичсэн тестүүд (`@ParameterizedTest` + `@CsvSource` / `@ValueSource`) нэмэхэд 28 тестээс 6 нь унасан (`results/mvn-test-red.txt`: `Tests run: 28, Failures: 6`). Унасан 6 тест = кодын 3 өөр байрлал дахь 3 алдаа.

| Алдаа № | Мөр / код | Спецификаци юу гэдэг | Тест яаж барив (`results/mvn-test-red.txt`) | Төрөл |
|---|---|---|---|---|
| 1 | `TicketPricing.java:36` `if (age <= 6)` | 0–5 нас үнэгүй, 6–17 нас 5000 | `basePriceAtBoundaries[3]` basePrice(6): `expected: <5000> but was: <0>` | Зааг (off-by-one) |
| 2 | `TicketPricing.java:42` `if (age > 65)` | 65–120 нас ахмад 4000 | `basePriceAtBoundaries[7]` basePrice(65): `expected: <4000> but was: <10000>` | Зааг (`>` / `>=`) |
| 3 | `TicketPricing.java:55` `price + price / 20` | weekend бол +20% | `finalPriceMatchesSpec[2]` (30, true, 1): `expected: <12000> but was: <10500>`; мөн `[5]` `<10200>`/`<8925>`, `[6]` `<6000>`/`<5250>`, `[7]` `<4800>`/`<4200>` | Тогтмол (5% ≠ 20%) |

Засвар — алдаа бүрд тусдаа commit, зөвхөн `src/main` өөрчлөгдсөн:

| Commit | Засвар | Улаан тест |
|---|---|---|
| `fix(#1)` | `age <= 6` → `age <= 5` | 6 → 5 |
| `fix(#2)` | `age > 65` → `age >= 65` | 5 → 4 |
| `fix(#3)` | `price / 20` → `price / 5` | 4 → 0 |

`results/mvn-verify-fixed.txt`: `You have 0 Checkstyle violations`, `Tests run: 28, Failures: 0`, `All coverage checks have been met`, `BUILD SUCCESS`. PR-ын Checks-д улаан → ногоон түүх хадгалагдсан.

### Self-review (PR #1, `review-checklist.md`)

| Олдвор | Checklist-ийн чиглэл | Шийдвэр |
|---|---|---|
| `TicketPricing.java:55` — `/ 5` нь "magic number"; 20%-ийг илэрхийлж байгаа нь ойлгомжгүй, алдаа #3 ч ийм тооноос үүссэн | 3. Уншигдах байдал | Няцаасан — засварын commit-д refactor холихгүй; тусдаа PR-аар |
| `TicketPricingTest.java:105` — хүүхэд/ахмад дээр weekend + group хослолын тест алга | 2. Тестүүд | Хүлээн авсан — PR #2-т `(12, true, 10) → 5100`, `(70, true, 10) → 4080` нэмсэн |

2-р олдворт "нэмэгдэл, хөнгөлөлтийн дарааллыг сольвол тест барих уу?" гэж асуусан ч бүх суурь үнэ 100-д хуваагддаг тул `int` тайралт гарахгүй, хоёр дараалал ижил үр дүн өгнө — тэр хэсэг нь худал дохио байв. Хослолын тест нэмэх нь өөрөө хэрэгтэй хэвээр.

## 4. PR #2 — mutation score (PIT)

PR #2: https://github.com/dawkabagana1122-afk/lab16-sqat/pull/2

| Үе шат | Файл | Generated | Killed | Score |
|---|---|---|---|---|
| Starter | `results/pit-start.txt` | 31 | 23 | 74% |
| PR #1-ийн дараа (before) | `results/pit-before.txt` | 31 | 31 | 100% |
| PR #2-ын дараа (after) | `results/pit-after.txt` | 31 | 31 | 100% |

Starter дээр амьд үлдсэн 8 мутантын 5 нь `ConditionalsBoundaryMutator` (`<` ↔ `<=`; 7-оос 2-ыг л барьсан), 1 нь `MathMutator`, 2 нь `RemoveConditional` байв — бүгд зааг эсвэл яг утга шалгаагүйгээс амьд үлдсэн. PR #1-ийн зааг утгын тестүүд (5/6, 17/18, 64/65, 120/121, groupSize 9/10) болон weekend-ийн яг утгын тестүүд бүгдийг нь устгаж score 100% болсон.

PR #2-т амьд мутант үлдээгүй тул шинэ мутант алах боломжгүй байв. Нэмсэн 2 тест кодыг өөрчлөөгүй тул мутантын тоо 31 хэвээр, score 100% хэвээр; харин мутант бүрийг илүү олон тест давхар алж байна (`Ran 135 tests` → `Ran 137 tests`).

## 5. Дүгнэлт

Алдаа #1 ба #2-ыг BVA-ийн зааг утгын тестүүд (`basePrice(6)`, `basePrice(65)`) барьсан бол алдаа #3-ыг EP-ийн `weekend = true` ангийн яг утгыг (`12000`) шалгадаг тестүүд барьсан. Starter-ийн `weekendCostsMore` тест зөвхөн "амралтын өдөр илүү үнэтэй" гэсэн чиглэлийг шалгадаг байсан тул `10500 > 10000` үнэн гарч ногоон хэвээр үлдсэн нь Лаб 11-ийн "сул assert"-ийн бодит жишээ юм. Starter-ийн 8 тест ангийн дунд орших 3, 12, 30, 70 насыг шалгадаг байсан бол алдаанууд зааг дээр (6, 65) байсан. Дунд утга дээр алдаатай код ч зөв хариу өгдөг тул тэдгээр тест бүгд ногоон гарч байв. Хамралт (JaCoCo) нь тест кодын мөр бүрээр дайрч өнгөрсөн эсэхийг, mutation score (PIT) нь кодыг эвдвэл тест үүнийг анзаарах эсэхийг хэмждэг. Эхэндээ хамралт 100% байхад mutation score 74% байсан бөгөөд `<` ↔ `<=` мутантын 7-оос ердөө 2-ыг барьж байсан; зааг утгын тестүүдийн дараа 100% болсон нь BVA ба mutation testing нэг асуудлыг өөр өөр талаас нь хардгийг харуулав. Хамгийн хэрэгтэй нь тестийг кодоос биш спецификациас бичих явдал байлаа — кодыг хараад тест бичсэн бол алдааг "зөв" гэж хуулж авах байсан. Бодит ажилд шинэ функц дээр эхлээд зааг утгын хүснэгт гаргаж, улаан тестээр алдааг баталж, дараа нь засна. Хамралт өндөр байлаа гээд тайвшрахгүй, хааяа PIT ажиллуулж тестийнхээ чанарыг шалгана.

## Командууд

```bash
mvn -B clean verify                                          # 3 хаалга: Checkstyle + тест + хамралт (80%)
mvn -B test-compile org.pitest:pitest-maven:mutationCoverage # PIT; тайлан target/pit-reports/index.html
```
