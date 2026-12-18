# AI review — PR #1 (feature/multiply-divide)

**AI:** Claude (claude.ai), Opus 5.5. **Оролт:** PR #1-ийн эхний commit-ийн diff (`git diff main...feature/multiply-divide`) ба `review-checklist.md`.
**Prompt:** "Доорх Java diff-ийг review-checklist.md-ийн 6 чиглэлээр (Correctness, Tests, Readability, Security, Design, Process) review хий. Олдвор бүрт файл, мөр, чиглэл, тайлбар өг."

## AI-ийн гаралт

| # | Файл / мөр | Чиглэл | AI-ийн олдвор |
|---|---|---|---|
| A1 | `Calculator.java` `return a * b;` | Correctness | `multiply` нь int overflow-ыг дуугүй залгина (`MAX_VALUE * 2 == -2`). `Math.multiplyExact` ашиглахыг санал болгож байна. |
| A2 | `Calculator.java` `return a / b;` | Correctness | `divide(Integer.MIN_VALUE, -1)` overflow хийж `MIN_VALUE` буцаана; тусгайлан зохицуулж тестлэх хэрэгтэй. |
| A3 | PR бүхэлдээ | Process | PR-д feature код ба `results/` нотолгооны файлууд холилдсон; тусдаа PR болговол review хялбар. |
| A4 | `CalculatorTest.java` `divideNegativeTruncatesTowardZero` | Readability | Тэг рүү таслагддаг гэдгийг (floor биш) кодонд тайлбарлавал сайн. |
| A5 | `Calculator.java` 0-д хуваах | Design | `IllegalArgumentException`-ий оронд Java-гийн стандарт `ArithmeticException` шидэх нь илүү зохимжтой. |

## Миний шийдвэр

| # | Шийдвэр | Үндэслэл |
|---|---|---|
| A1 | ✅ Хүлээн авсан | Бодит алдаа. `Math.multiplyExact` + `multiplyOverflowThrows` тест нэмсэн. |
| A2 | ✅ Хүлээн авсан | Бодит BVA тохиолдол. `ArithmeticException` шидэж, 2 тест нэмсэн. |
| A3 | ❌ Няцаасан | Лабын удирдамж Хэсэг 1-ийн `results/` файлуудыг PR #1-д нэмэхийг шууд шаардсан (main хамгаалагдсан тул). Файлууд нь зөвхөн текст лог, review-д саад болохгүй. |
| A4 | ✅ Хүлээн авсан | Javadoc-д "яагаад" гэсэн тайлбар нэмсэн. |
| A5 | ❌ Няцаасан (худал дохио) | Лабын TODO `IllegalArgumentException("0-д хуваах боломжгүй")`-г шууд шаардсан. |

**Дүн:** 5 олдвороос 3-ыг хүлээн авч, 2-ыг (40%) няцаасан. Няцаасан хоёр нь техникийн хувьд буруу биш ч лабын шаардлагыг (TODO-д заасан exception, results/-ийг PR #1-д нэмэх) AI мэдээгүйгээс үүссэн худал дохио. Лекц 15-д дурдсан ~25%-аас өндөр гарсан нь олдворын тоо цөөн (5), AI төслийн контекстгүй ерөнхий "best practice" санал болгосонтой холбоотой.
