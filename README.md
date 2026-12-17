# Лаборатори 15 — Git workflow, PR review ба CI

Оюутан: **Л. Ирмүүн · B232270021**

F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест · 2026 оны намар

Ажлын гүйцэтгэхдээ бусадтай хамтарсан эсэх: Ганцаарчилсан

## Ажлын орчин

[Java болон Maven-ийн хувилбарын бүтэн гаралт](results/versions.txt)

```text
openjdk version "21.0.13.1" 2026-11-17
OpenJDK Runtime Environment (build 21.0.13.1+2-1-24.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 21.0.13.1+2-1-24.04.1-Ubuntu, mixed mode, sharing)
Apache Maven 3.8.7
Maven home: /usr/share/maven
Java version: 21.0.13.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-21-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "7.0.0-44-generic", arch: "amd64", family: "unix"
```

Локал орчинд JDK 21 дээр [Maven Compiler Plugin 3.13.0](pom.xml) ашиглан Java 17-д зориулж хөрвүүлэв. [GitHub Actions](.github/workflows/ci.yml) дээр Temurin 17 ашиглаж, `build` ажлаар `mvn -B verify` командыг ажиллуулав.

## 1. Анхны төсөл ба main салбарын хамгаалалт

[Эхний commit](https://github.com/IrmuunSolo/lab15-SW-QA-test/commit/eeecb3c4568cc5da241774aa339543e7b1425160) дээр `add`, `subtract` үйлдлийн дөрвөн тест давж, Checkstyle зөрчил илрүүлээгүй. JaCoCo-ийн шугамын хамралт 80%-ийн босгыг хангасан. [Локал лог](results/mvn-verify-start.txt) болон [анхны CI](https://github.com/IrmuunSolo/lab15-SW-QA-test/actions/runs/50117312212) ижил үр дүнтэй байв.

[Protect main](https://github.com/IrmuunSolo/lab15-SW-QA-test/rules/29832726) дүрмийг дараах байдлаар тохируулав.

| Тохиргоо | Утга |
|---|---|
| Төлөв ба хамрах салбар | Active, үндсэн салбар `main` |
| Pull request | Заавал нээнэ. Ганцаарчилсан хувилбарт шаардлагатай зөвшөөрлийн тоо 0 |
| Заавал давах шалгалт | GitHub Actions-ийн `build` |
| Салбарын шинэчлэл | Нэгтгэхийн өмнө `main`-ийн сүүлийн өөрчлөлтүүдийг авсан байна |
| Дүрмийг тойрох эрх | Миний админ эрхээр шууд push хийх оролдлогыг GitHub хориглосон |
| Force push ба салбар устгах | Хориглосон |

README-д туршилтын нэг мөр нэмээд `main` руу шууд push хийхэд GitHub өөрчлөлтийг хүлээж авсангүй. [Татгалзсан лог](results/direct-push-rejected.txt)-т хоёр шаардлагыг тодорхой заасан.

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
git push exit=1, tee exit=0
```

Түр commit-ийг локал түүхээс буцааж, эхний шалгалтуудын логийг PR #1-ээр нэгтгэв.

## 2. Үржүүлэх, хуваах үйлдэл ба кодын review

[PR #1](https://github.com/IrmuunSolo/lab15-SW-QA-test/pull/1) дээр `feature/multiply-divide` салбараас `multiply` болон `divide` методуудыг тесттэй нь нэмэв. Бүхэл тоон хуваалтын үр дүнг тэг рүү тоймлодгийг `divide(-7, 2) == -3` тохиолдлоор шалгав. Тэгээр хуваахад `assertThrows` ашиглан `IllegalArgumentException` шидсэн эсэхийг шалгаж, мессежийг нь «0-д хуваах боломжгүй» гэсэн утгатай тулгав.

| Үе шат | Тест | Алдаа, уналт, алгасалт | GitHub Actions |
|---|---:|---:|---|
| [Review-ийн өмнө](results/mvn-verify-pr1.txt) | 13 | 0 | [67eaf4b · амжилттай](https://github.com/IrmuunSolo/lab15-SW-QA-test/actions/runs/50125362485) |
| [Review-ийн дараа](results/mvn-verify-pr1-review.txt) | 17 | 0 | [b9c7699 · амжилттай](https://github.com/IrmuunSolo/lab15-SW-QA-test/actions/runs/50139980584) |

### Өөрийн review ба засвар

[Зургаан чиглэлийн checklist](review-checklist.md)-ээр зөв байдал, тест, уншигдах байдал, аюулгүй байдал, дизайн, ажлын явцыг шалгав. Хоёр сэтгэгдэлд хариулж, дөрвөн тест нэмээд хэлэлцүүлгүүдийг хаав.

| Олдвор | Checklist-ийн чиглэл | Миний шийдвэр ба үндэслэл |
|---|---|---|
| [Үржвэр `int`-ийн хязгаараас давж болно](https://github.com/IrmuunSolo/lab15-SW-QA-test/pull/1#discussion_r4967293248) | Зөв байдал | Хэсэгчлэн зөвшөөрөв. `Integer.MAX_VALUE × 1` болон `Integer.MIN_VALUE ÷ 1` заагийн тест нэмэв. Хязгаар хэтэрвэл exception шидэх шаардлага байгаагүй тул `Math.multiplyExact` руу шилжүүлээгүй. Хэтрэлтийн эрсдэл хэвээр үлдсэн. |
| [Сөрөг хуваагчтай тест дутуу](https://github.com/IrmuunSolo/lab15-SW-QA-test/pull/1#discussion_r4967306830) | Тест | Зөвшөөрөв. `divide(7, -2) == -3` болон `divide(-7, -2) == 3` тохиолдлуудаар үр дүнгийн тэмдэг, бутархай хэсгийн таслалтыг шалгав. |

### AI review-ийн шийдвэр

Claude Sonnet 5.5-д PR #1-ийн `eeecb3c`-аас `67eaf4b` хүртэлх өөрчлөлт, checklist-ийг өгч шалгуулсан. [AI-ийн эх хариу](review-ai.md) болон [PR дээрх шийдвэрүүд](https://github.com/IrmuunSolo/lab15-SW-QA-test/pull/1#issuecomment-7818228525)-ийг хадгалав.

- **A1.** Заагийн тест нэмэх саналыг зөвшөөрч, хэтрэлтийн үед exception шидэх өөрчлөлтийг дээрх үндэслэлээр хийгээгүй.
- **A2.** Maven логт локал хэрэглэгчийн нэр, хавтасны зам харагдсан. Нууц түлхүүр, токен илрээгүй. Замыг далдлах саналыг няцааж, нотолгооны эх мөрүүдийг хэвээр үлдээв.

PR #1-ийг нэгтгэсний дараа [main дээрх build](https://github.com/IrmuunSolo/lab15-SW-QA-test/actions/runs/50140727308) амжилттай дуусав.

## 3. PR #2 дээр CI яагаад хоёр удаа унасан бэ?

[PR #2](https://github.com/IrmuunSolo/lab15-SW-QA-test/pull/2) дээр `percentOf` методыг гурван commit-оор хэрэгжүүлэв. Локал шалгалт бүрд `mvn -B -Dstyle.color=never verify` командыг ажиллуулж, гаралтыг тусад нь хадгалав.

| Commit ба CI | Checkstyle | Тест | Шугамын хамралт | Үр дүн ба локал лог |
|---|---|---|---|---|
| [b04f186](https://github.com/IrmuunSolo/lab15-SW-QA-test/actions/runs/50142127662) | 6 зөрчил | Ажиллаагүй | Хэмжээгүй | [Checkstyle дээр унасан](results/pr2-1-checkstyle.txt) |
| [97e3e61](https://github.com/IrmuunSolo/lab15-SW-QA-test/actions/runs/50143076349) | 0 зөрчил | 17/17 | 7/10 буюу 70% | [JaCoCo дээр унасан](results/pr2-2-coverage.txt) |
| [4679703](https://github.com/IrmuunSolo/lab15-SW-QA-test/actions/runs/50143670591) | 0 зөрчил | 20/20 | 10/10 буюу 100% | [Бүх шалгалт давсан](results/pr2-3-green.txt) |

### Эхний commit — Checkstyle

Методын нэрийг `Percent_Of` гэж бичиж, `if`-ийн хаалт болон хоёр операторын хоёр талын зайг зориуд орхив. [Checkstyle-ийн дүрмээр](checkstyle.xml) нэршлийн нэг, хаалтын нэг, зайны дөрвөн зөрчил илрэв.

```text
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[37,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[38,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[39,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[39,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[39,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[39,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations. -> [Help 1]
```

[pom.xml](pom.xml)-д Checkstyle-ийн `check` зорилтыг Maven-ийн `validate` шатанд холбосон. Энэ шатанд build зогссон тул JaCoCo-ийн `prepare-agent` ажиллах `initialize`, Surefire тест ажиллуулах `test`, хамралт шалгах `verify` шатанд хүрээгүй. Иймээс эхний логт JaCoCo-ийн мөр байхгүй.

### Хоёр дахь commit — JaCoCo

Нэрийг `percentOf` болгож, хаалт болон зайг зассан ч тест нэмээгүй. Өмнөх 17 тест бүгд давсан боловч шинэ методын гурван мөр ажиллаагүй тул хамралт 80%-ийн босгоос доош оров.

```text
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
```

### Гурав дахь commit — бүх шалгалт амжилттай

[CalculatorTest.java](src/test/java/mn/edu/must/sqat/CalculatorTest.java)-д `percentOf(1, 4) = 25.0`, `percentOf(1, 8) = 12.5`, `percentOf(5, 0) = 0.0` гэсэн гурван тохиолдлыг `1e-9` нарийвчлалтай шалгав. [Calculator.java](src/main/java/mn/edu/must/sqat/Calculator.java)-ийн гүйцэтгэх 10 мөр, 4 салаа бүгд хамрагдав.

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 20, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
mvn verify exit=0, tee exit=0
```

Өөрийн review-г PR #2 дээр илгээж, өөрчлөлтийг `main` салбарт нэгтгэв. [Нэгтгэсний дараах CI](https://github.com/IrmuunSolo/lab15-SW-QA-test/actions/runs/50144757070) дээр 20 тест бүгд давсан.

## Дүгнэлт

PR #1-ийн анхны 13 тест бүгд давсан ч сөрөг хуваагчтай жишээ дутуу байсныг код уншихдаа анзаарсан. Хоёр сөрөг тоог хуваах тест нэмснээр үр дүнгийн тэмдгийг тусад нь шалгах боломжтой болов. Мөн заагийн утга дээр зөв ажиллах, утгын хязгаар хэтрэх хоёр өөр нөхцөл гэдгийг review хийхдээ ялгаж үзсэн. PR #2 дээр Checkstyle хоёр операторын эргэн тойронд орхисон дөрвөн зайг мөр, баганаар нь зааж өгсөн. JaCoCo өмнөх 17 тест давсан ч шинэ методын гурван мөр огт ажиллаагүйг хэмжиж харуулсан. Хэв маяг болон тестийн засварыг тусдаа commit болгосноор аль өөрчлөлт ямар шалгалтад нөлөөлснийг шууд харж, Лекц 15-ын «жижиг PR, түргэн эргэлт» зарчмын ач холбогдлыг ойлгосон. Цаашид курсын төсөлдөө үндсэн салбараа хамгаалж, шинэ функц бүрийг тесттэй нь жижиг PR-аар оруулж, review хийхдээ хамралтын хувиас гадна оролтын утгуудыг шалгана.
