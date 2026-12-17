# PR #1 — AI туслахын review (эхний шүүлт)

PR #1-ийн diff-ийг (`feat: multiply and divide with tests`) `review-checklist.md`-тэй хамт AI туслахад өгч 6 чиглэлээр review хийлгэсэн. Доор AI-ийн гаралт, дараа нь олдвор бүрийн талаарх миний шийдвэр.

## AI-ийн гаралт

1. **[Зөв байдал]** Calculator.java:30 — `divide` дээр `Integer.MIN_VALUE / -1` нь int overflow үүсгэнэ; `multiply` (Calculator.java:22) мөн overflow-д хамгаалалтгүй. Хүндрэл: дунд. Засвар: `Math.multiplyExact` ашиглах эсвэл `a == Integer.MIN_VALUE && b == -1`-ийг тусад нь зохицуулах.
2. **[Тестүүд]** CalculatorTest.java — `Integer.MAX_VALUE`, `Integer.MIN_VALUE` хязгаарын тест байхгүй. Хүндрэл: дунд. Засвар: `multiply(Integer.MAX_VALUE, 2)`, `divide(Integer.MIN_VALUE, -1)` тест нэмэх.
3. **[Тестүүд]** CalculatorTest.java:89 — `assertThrows` нь exception-ий мессежийг шалгахгүй. Хүндрэл: бага. Засвар: `ex.getMessage()`-ийг `assertEquals`-ээр шалгах.
4. **[Тестүүд]** CalculatorTest.java — `divide(0, 5)` (хуваагдагч 0) тест байхгүй. Хүндрэл: бага.
5. **[Дизайн]** Calculator.java:25-31 — `divide` тэг рүү таслах зан төлөвийг Javadoc-д заагаагүй. Хүндрэл: бага.
6. **[Уншигдах байдал]** Calculator.java:25 — Javadoc-д `@throws` tag байхгүй. Хүндрэл: бага.

Аюулгүй байдал, Процесс: асуудалгүй.

## Миний шийдвэр

| # | AI-ийн олдвор | Шийдвэр | Үндэслэл |
|---|---|---|---|
| 1 | int overflow (`multiply`, `MIN_VALUE / -1`) | **Няцаасан** | Одоо байгаа `add`, `subtract` ч Java-гийн `int` дүрмээр overflow хийдэг; зөвхөн шинэ хоёр методыг `Math.*Exact` болговол класс доторх зан төлөв зөрөлдөнө. Энэ PR-ийн хүрээ (multiply, divide нэмэх)-ээс гадуур — тусдаа issue. |
| 2 | MAX/MIN хязгаарын тест | **Няцаасан** | №1-ийг өөрчлөхгүй тул overflow-ыг "зөв" гэж түгжих тест нэмэх нь утгагүй. |
| 3 | exception-ий мессеж шалгаагүй | **Хүлээн авсан** | `divideByZeroThrows`-д `assertEquals("0-д хуваах боломжгүй", ex.getMessage())` нэмсэн. |
| 4 | `divide(0, 5)` тест алга | **Хүлээн авсан** | `divideZeroByNumber` тест нэмсэн. |
| 5 | тэг рүү таслалтыг Javadoc-д заагаагүй | **Хүлээн авсан** | Javadoc-д `divide(-7, 2) == -3` гэж тодорхой бичсэн. |
| 6 | `@throws` tag алга | **Хүлээн авсан** | `@throws IllegalArgumentException b == 0 үед` нэмсэн. |

6 олдвороос 4-ийг хүлээн авч, 2-ыг (33%) энэ PR-ийн хувьд худал дохио гэж үзэж няцаасан.
