# Лаб 15 — Git workflow, PR review, CI

- **Овог нэр:** Д. Баттөмөр
- **Оюутны код:** B242270025
- **Хичээл:** F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест (2026)
- **Хэлбэр:** ганцаараа (Хэсэг 3-ын нөөц хувилбар)

`results/versions.txt`:

```
openjdk version "21.0.13" 2026-10-20
OpenJDK Runtime Environment (build 21.0.13+9-1-deb13u2-Debian)
OpenJDK 64-Bit Server VM (build 21.0.13+9-1-deb13u2-Debian, mixed mode, sharing)
[1mApache Maven 3.9.9[m
Maven home: /usr/share/maven
Java version: 21.0.13, vendor: Debian, runtime: /usr/lib/jvm/java-21-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "6.12.107+deb13-amd64", arch: "amd64", family: "unix"
```

Maven төсөл: энгийн тооны машин + гурван хаалгатай CI (`mvn -B verify`):

1. **Checkstyle** (`validate` үе шат) — кодын хэв маяг (`checkstyle.xml`)
2. **Surefire** (`test` үе шат) — нэгжийн тестүүд
3. **JaCoCo** (`verify` үе шат) — шугамын хамралт ≥ 80%

Эхлэлийн шалгалт (`results/mvn-verify-start.txt`):

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

---

## Хэсэг 1: Хамгаалагдсан main

Ruleset (Settings → Rules → Rulesets), Target: `main`, Enforcement: **Active**:

- Require a pull request before merging — Required approvals: **0** (ганцаараа; GitHub авторт өөрийн PR-ыг approve хийлгэдэггүй)
- Require status checks to pass — **build**
- Require branches to be up to date before merging
- Block force pushes
- Bypass list: **хоосон**

`main` руу шууд push хийхэд татгалзсан (`results/direct-push-rejected.txt`):

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
error: failed to push some refs to 'https://github.com/Batoa7/lab15.git'
```

Тиймээс `results/` болон README-ийн бүх өөрчлөлт зөвхөн PR-аар орсон.

---

## Хэсэг 2–3: PR #1 — multiply, divide + review

**PR #1:** https://github.com/Batoa7/lab15/pull/1 (`feature/multiply-divide`, Squash and merge)

- `multiply(a, b)`; `divide(a, b)` — `b == 0` үед `IllegalArgumentException("0-д хуваах боломжгүй")`.
- Тестүүд: multiply — эерэг, 0, сөрөг, 1; divide — энгийн, таслагдах (`divide(-7, 2) == -3`), сөрөг хуваагч, 0-д хуваах (`assertThrows`). Метод нэрс camelCase.

Локал шалгалт (`results/mvn-verify-pr1.txt`):

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

### Review-ийн олдворууд

Ганцаараа хийсэн тул PR нээснээс 1+ цагийн дараа өөрийн PR-аа `review-checklist.md`-ээр "өөр хүний нүдээр" шалгаж **Files changed** дээр мөр бүрт inline сэтгэгдэл бичсэн. Мөн diff-ийг AI туслахаар review хийлгэж, гаралтыг `review-ai.md`-д хадгалан олдвор бүрийн шийдвэрийг PR-ын сэтгэгдэлд бичсэн.

| # | Олдвор (мөр) | Эх сурвалж | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|---|---|
| 1 | `Calculator.java:25` — `divide(-7, 2)` нь -4 биш -3 буцаана (тэг рүү таслана); Javadoc-д үүнийг заагаагүй, `@throws` ч алга | Хүн + AI (№5, №6) | 3. Уншигдах байдал / 5. Дизайн | **Зассан** — Javadoc-д таслах дүрэм, жишээ, `@throws` нэмсэн |
| 2 | `CalculatorTest.java:89` — `assertThrows` зөвхөн төрлийг шалгаж байна, мессеж зөв эсэхийг шалгаагүй | Хүн + AI (№3) | 2. Тестүүд | **Зассан** — `assertEquals("0-д хуваах боломжгүй", ex.getMessage())` |
| 3 | `Calculator.java:22` — `multiply(Integer.MAX_VALUE, 2)` overflow болж сөрөг тоо буцаана, зориуд уу? | Хүн + AI (№1) | 1. Зөв байдал | **Няцаасан** — `add`, `subtract` ч `int`-ийн дүрмээр overflow хийдэг; зөвхөн шинэ методыг өөрчилбөл зан төлөв зөрөлдөнө, энэ PR-ийн хүрээнээс гадуур |
| 4 | хуваагдагч 0 (`divide(0, 7)`) тест алга | AI (№4) | 2. Тестүүд | **Зассан** — `divideZeroByNumber` тест нэмсэн |
| 5 | `Integer.MIN_VALUE`, `MAX_VALUE` хязгаарын тест алга | AI (№2) | 2. Тестүүд | **Няцаасан** — №3-ыг өөрчлөхгүй тул overflow-ыг түгжих тест нэмэхгүй |

Засварыг `fix: address review findings` commit-оор PR-д нэмсний дараа CI дахин ногоон болж, Squash and merge хийсэн.

---

## Хэсэг 4: PR #2 — улаан CI-ийг зориуд үзэх

**PR #2:** https://github.com/Batoa7/lab15/pull/2 (`feature/percent`, 3 commit: улаан → улаан → ногоон)

**1-р commit — Checkstyle улаан** (`feat: percent (deliberately bad)`, `results/pr2-1-checkstyle.txt`):

```
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[40,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[41,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[42,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[42,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[42,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[42,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[INFO] BUILD FAILURE
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations. -> [Help 1]
```

**2-р commit — JaCoCo улаан** (`style: fix percentOf naming, braces and spacing`, `results/pr2-2-coverage.txt`):

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

**3-р commit — ногоон** (`test: percentOf tests incl. b == 0`, `results/pr2-3-green.txt`):

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

**Яагаад эхний логт JaCoCo гараагүй вэ:** Maven-ий lifecycle үе шатууд дарааллаар ажилладаг: `validate → compile → test → package → verify`. Checkstyle нь хамгийн эхний `validate` үе шатад холбогдсон тул 6 зөрчил олдмогц build тэнд зогсож, `test` (Surefire) ба `verify` (JaCoCo-гийн хамралтын шалгалт) огт ажиллаагүй. Хэв маягийг зассаны дараа л тестүүд ажиллаж, `verify` үе шатад `percentOf`-ийн тестгүй 3 мөрөөс болж хамралт 0.70 < 0.80 гэж унасан. Тест нэмэхэд гурван хаалга бүгд давж, merge хийх боломжтой болсон.

---

## Дүгнэлт

Review нь CI-ийн барьж чадахгүй зүйлийг олсон: `divide(-7, 2)` тэг рүү таслах зан төлөв баримтжуулаагүй, exception-ий мессеж шалгагдаагүй, `multiply`-ийн overflow зэрэг нь Checkstyle, тест, хамралт бүгд ногоон байхад л үлдсэн асуудлууд байв — хамралт 100% байсан ч тест юуг *шалгаж* байгааг зөвхөн хүн уншиж үнэлдэг. Харин CI нь хүний амархан алгасдаг механик зүйлсийг алдаагүй барьсан: `Percent_Of` нэршил, `{}`-гүй `if`, операторын зай зэрэг 6 зөрчил, мөн тестгүй 3 мөрийн хамралтын уналтыг хэн ч санахгүйгээр merge товчийг түгжиж зогсоосон. AI-ийн 6 олдвороос 2 нь (33%) энэ PR-ийн хувьд няцаагдсан нь Лекц 15-д дурдсан ~25% худал дохиотой ойролцоо гарсан тул AI-г эхний шүүлтүүр болгож болох ч эцсийн шийдвэрийг хүн гаргах ёстой. PR бүр жижиг (PR #1 ~70 мөр, PR #2 нэг метод) байсан тул diff-ийг бүтнээр нь уншиж, CI-ийн аль хаалга яагаад унасныг логоос шууд олж чадсан нь "жижиг PR, түргэн эргэлт" зарчмыг өөрийн туршлагаар баталсан. Хамгаалагдсан main нь алдаатай кодыг "дараа нь засна" гэж оруулах боломжийг бүрэн хаадаг тул чанар процессоор хангагддаг. Энэ урсгалыг (feature branch → PR → review → ногоон CI → merge) курсын төслүүддээ, ялангуяа багаар ажиллахад заавал хэрэглэнэ.

---

## Нэмэлт даалгавар: AI-г эхний шүүлтүүр болгох

PR #1-ийн diff-ийг `review-checklist.md`-тэй хамт AI туслахад өгч 6 чиглэлээр review хийлгэсэн (бүтэн гаралт: `review-ai.md`). AI-ийн олдворуудыг өөрийн (хүний) inline review-тэй харьцуулав:

| Олдвор | Хүн | AI | Эцсийн шийдвэр |
|---|---|---|---|
| `multiply` / `divide` int overflow (`Calculator.java:22`) | ✓ | ✓ (№1) | Няцаасан — худал дохио |
| `Integer.MIN_VALUE` / `MAX_VALUE` хязгаарын тест | — | ✓ (№2) | Няцаасан — худал дохио |
| `assertThrows` мессеж шалгаагүй (`CalculatorTest.java:89`) | ✓ | ✓ (№3) | Зассан |
| `divide(0, x)` тест алга | — | ✓ (№4) | Зассан |
| Тэг рүү таслалт Javadoc-д алга (`Calculator.java:25`) | ✓ | ✓ (№5) | Зассан |
| `@throws` tag алга | — | ✓ (№6) | Зассан |
| **Нийт олдвор** | **3** | **6** | |
| **Худал дохио** | 1 / 3 (33%) | 2 / 6 (33%) | |

AI нь хүний олсон 3 олдворыг бүгдийг нь давтан олж, дээр нь хүний алгассан 2 бодит олдвор (`divide(0, x)` тест, `@throws`) нэмж өгсөн тул эхний шүүлтүүрийн хувьд хамралт нь илүү өргөн байв. Гэвч AI-ийн 6 олдвороос 2 нь (33%) энэ PR-ийн хүрээнд худал дохио байсан нь Лекц 15-д дурдсан ~25%-иас арай өндөр боловч ойролцоо гарсан. Худал дохионууд нь кодын *контекстийг* (одоо байгаа `add`, `subtract` ч `int`-ийн дүрмээр overflow хийдэг) харгалзаагүйгээс үүссэн — AI зөвхөн diff-ийг харж, класс доторх нийцтэй байдлыг жигнэж чадаагүй. Хүний review ч мөн overflow-ыг асуулт хэлбэрээр тавьж, дараа нь өөрөө няцаасан тул худал дохионы хувь адил (33%) байсан ч хүн шийдвэр гаргахдаа үндэслэлээ тайлбарлаж чадсан. Дүгнэвэл AI-г review-ийн эхний шүүлтүүр болгоход хурдан, өргөн хамралт өгдөг ч олдвор бүрийг хүлээн авах эсвэл няцаах эцсийн шийдвэрийг хүн контекст дээр үндэслэн гаргах ёстой.
