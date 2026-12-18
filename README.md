# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

**Оюутан:** Б.Хишигцогзол, B222270834 · GitHub: [tsoozo](https://github.com/tsoozo)
**Хувилбар:** ганцаарчилсан (хамтрагчгүй, Required approvals = 0)

**Орчин** (`results/versions.txt`):

```text
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-26.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-26.04.1-Ubuntu, mixed mode, sharing)
[1mApache Maven 3.9.12[m
Maven home: /usr/share/maven
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.18.58.1-microsoft-standard-wsl2", arch: "amd64", family: "unix"
```

Maven төсөл: энгийн тооны машин + гурван хаалгатай CI (`mvn -B verify`):

1. **Checkstyle** — кодын хэв маяг (`checkstyle.xml`), `validate` үе шат
2. **Surefire** — нэгжийн тестүүд, `test` үе шат
3. **JaCoCo** — шугамын хамралт ≥ 80%, `verify` үе шат

```bash
mvn verify
```

## Хэсэг 1 — Хамгаалагдсан main

`main` branch-д идэвхжүүлсэн ruleset (Settings → Rules → Rulesets, Target: `main`, Enforcement: Active):

- Require a pull request before merging — Required approvals: **0** (ганцаараа; GitHub авторт өөрийн PR-ыг approve хийлгэдэггүй)
- Require status checks to pass — **build** (GitHub Actions `ci` workflow)
- Require branches to be up to date before merging
- Block force pushes
- Bypass list: хоосон

`main` руу шууд push хийхэд GitHub татгалзсан (`results/direct-push-rejected.txt`):

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## Хэсэг 2–3 — PR #1: multiply, divide + review

PR: https://github.com/tsoozo/lab15-sqat/pull/1

`multiply`, `divide` (0-д хуваахад `IllegalArgumentException`) ба 8 тест нэмсэн. Review-ийн дараа overflow-ын хамгаалалт ба 3 тест нэмэгдэж нийт 15 тест болсон (`results/mvn-verify-pr1.txt`).

PR нээснээс 1+ цагийн дараа өөрийн PR-аа `review-checklist.md`-ээр шалгаж 4 inline сэтгэгдэл бичсэн. Мөн Claude-д diff-ээ өгч review хийлгэсэн (`review-ai.md`).

| # | Олдвор (мөр) | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|---|
| 1 | `multiply`: `MAX_VALUE * 2` дуугүй overflow хийж `-2` буцаана | Correctness (хязгаарын утга) | **Зассан** — `Math.multiplyExact`, тест `multiplyOverflowThrows` |
| 2 | `divide(Integer.MIN_VALUE, -1)` overflow, тестгүй | Correctness / Tests | **Зассан** — `ArithmeticException`, 2 тест нэмсэн |
| 3 | `-7 / 2 == -3` (floor биш) гэдгийг тайлбарлаагүй | Readability | **Зассан** — Javadoc-д тайлбар нэмсэн |
| 4 | 0-д хуваах алдааны мессеж дотоод мэдээлэл задруулах уу? | Security | **Няцаасан** — мессеж зөвхөн оролтын дүрмийг хэлдэг, stack trace/дотоод нэр агуулахгүй |

## Хэсэг 4 — PR #2: улаан CI-г зориуд үзэх

PR: https://github.com/tsoozo/lab15-sqat/pull/2

PR #2 гурван commit-тэй бөгөөд commit бүрийн CI-ийн дүн Checks таб дээр хадгалагдсан:

**1-р commit — Checkstyle улаан** (`results/pr2-1-checkstyle.txt`):

```text
[ERROR] .../Calculator.java:45:19: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'. [MethodName]
[ERROR] .../Calculator.java:46:9: 'if' construct must use '{}'s. [NeedBraces]
[ERROR] .../Calculator.java:47:17: '*' is not followed by whitespace. [WhitespaceAround]
[ERROR] .../Calculator.java:47:17: '*' is not preceded with whitespace. [WhitespaceAround]
[ERROR] .../Calculator.java:47:23: '/' is not followed by whitespace. [WhitespaceAround]
[ERROR] .../Calculator.java:47:23: '/' is not preceded with whitespace. [WhitespaceAround]
[ERROR] Failed to execute goal ...maven-checkstyle-plugin:3.3.1:check (checkstyle-check) ...: You have 6 Checkstyle violations.
```

**2-р commit — JaCoCo улаан** (хэв маяг зассан, тест нэмээгүй; `results/pr2-2-coverage.txt`):

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.75, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

Удирдамжид 0.70 гэж бичсэн ч миний хувилбарт 0.75 гарсан: PR #1-ийн review-ээр `divide`-д overflow-ын шалгалт нэмэгдэж хамрагдсан мөрийн тоо өссөн тул харьцаа өөр болсон. Гэхдээ 80%-иас доош тул хаалга мөн л унасан.

**3-р commit — ногоон** (`percentOf`-д 3 тест, `b == 0` салааг оролцуулан; `results/pr2-3-green.txt`):

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 18, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

**Яагаад эхний логт JaCoCo гараагүй вэ?** Maven-ий lifecycle нь `validate → compile → test → package → verify` гэсэн дараалалтай бөгөөд нэг үе шат унавал дараагийнх нь огт ажиллахгүй. Checkstyle-ын `check` goal нь хамгийн эхний `validate` үе шатанд холбогдсон тул зөрчил олмогц build зогсож, `test` (Surefire) болон `verify` (JaCoCo-гийн `check`) үе шат хүртэл явсангүй. Тиймээс хаалгуудыг нэг нэгээр нь харахын тулд эхлээд хэв маягийг засаж, дараа нь тест нэмэх шаардлагатай болсон.

## Дүгнэлт

Review-гээр CI барьж чадахгүй зүйлийг олсон: `multiply`-ийн дуугүй overflow ба `divide(Integer.MIN_VALUE, -1)` нь Checkstyle-ыг давж, тестүүд ногоон, хамралт 100% байсан ч буруу үр дүн өгөх байсан — хамралт өндөр байх нь хязгаарын утгыг тестэлсэн гэсэн үг биш. Мөн "яагаад -3 гэж" гэх мэт уншигдах байдлын асуудлыг зөвхөн хүн анзаарна. Харин CI нь хүн нүдээр амархан алгасах зүйлсийг механикаар, алдаагүй барьсан: 6 хэв маягийн зөрчил, тестгүй 3 мөрөөс болж хамралт 0.75 болсныг агшин зуур илрүүлж merge товчийг түгжсэн. Хоёр PR хоёулаа 200 мөрөөс бага байсан тул review хийхэд хэдхэн минут зарцуулагдаж, засвар хийх эргэлт хурдан байсан нь Лекц 15-ын "жижиг PR, түргэн эргэлт" зарчмыг батлав. Ганцаараа өөрийн кодоо 1 цагийн дараа шалгахад ч бодит олдвор гарсан нь review-ийн checklist үр дүнтэйг харуулсан. AI review хурдан боловч 5 олдвороос 2 нь лабын шаардлагыг мэдэлгүй гаргасан худал дохио байсан тул хүний шүүлт заавал хэрэгтэй. Хамгаалагдсан main, PR, ногоон CI-ийн энэ процессыг курсын төслүүддээ, ялангуяа багаар ажиллахдаа заавал хэрэглэнэ.

## Нэмэлт — AI review-г хүний review-тэй харьцуулах

| Олдвор | Хүн (би) | AI (Claude) |
|---|---|---|
| multiply overflow | ✅ | ✅ |
| divide MIN_VALUE / -1 | ✅ | ✅ |
| -7/2 тайлбар | ✅ | ✅ |
| Алдааны мессежийн аюулгүй байдал | ✅ (няцаасан) | — |
| results/ нэг PR-д холилдсон | — | ✅ (няцаасан) |
| ArithmeticException ашиглах | — | ✅ (няцаасан) |

Гурван бодит алдааг хүн, AI хоёулаа олсон нь жижиг, энгийн кодонд AI эхний шүүлтүүр болж чадахыг харуулж байна. AI-ийн 5 олдвороос 2 нь (40%) худал дохио байсан нь Лекц 15-ын ~25%-аас өндөр; шалтгаан нь AI лабын TODO болон удирдамжийг мэдээгүй явдал. Миний өөрийн 4 олдвороос 1 нь (25%) мөн няцаагдсан. Иймд AI-г хурдан эхний шүүлтүүр болгож, эцсийн шийдвэрийг контекст мэддэг хүн гаргах нь зөв гэж дүгнэв.
