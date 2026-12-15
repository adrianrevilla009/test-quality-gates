# test-quality-gates

Five small Maven projects that turn test and code quality into build gates (mutation score, architecture rules, coverage, static analysis, flaky-test quarantine) and show each gate failing on purpose, using a tiny Orders domain.

## What is inside

| Folder | What it shows | Run |
| --- | --- | --- |
| [`pitest`](./pitest) | PIT mutation testing with a 90% threshold; a coverage-only test scores 40% and fails the gate | `mvn -B test-compile org.pitest:pitest-maven:mutationCoverage` |
| [`archunit`](./archunit) | ArchUnit layer and cycle rules for web, service and repo packages, checked against a good and a deliberately bad package | `mvn -B test` |
| [`jacoco-allure`](./jacoco-allure) | JaCoCo check requiring 80% line and branch coverage, plus an Allure report from the same run | `mvn -B clean verify allure:report` |
| [`static-analysis-spotbugs-errorprone-checkstyle`](./static-analysis-spotbugs-errorprone-checkstyle) | Error Prone, Checkstyle and SpotBugs as gates, with sample files that make each one fail | `mvn -B clean verify` |
| [`test-flakiness-quarantine`](./test-flakiness-quarantine) | A `@Quarantine` tag that removes tests from the blocking build, with a non-blocking retry job | `mvn -B clean test` |

## Repository layout

```
test-quality-gates/
├── pitest/                                          # mutation testing (PIT) + weak-test profile
├── archunit/                                        # ArchUnit layer and cycle rules, good vs bad package
├── jacoco-allure/                                   # JaCoCo coverage gate + Allure report
├── static-analysis-spotbugs-errorprone-checkstyle/  # three static analysers as gates, bad-* profiles
├── test-flakiness-quarantine/                       # @Quarantine tag, retry profiles, policy test
├── LICENSE                                          # MIT
└── README.md
```

There is no parent POM: each folder is an independent Maven project (`maven.compiler.release` 21, JUnit 5) and can be copied out on its own.

## Prerequisites

- Java 21
- Maven 3.9 or newer
- Network access on the first run to download plugins (the Allure command also downloads the Allure CLI)

## Expected outcomes at a glance

Each lab has a command that must pass and one that must fail. The failing one is the point: it proves the gate works.

| Folder | Passes | Fails on purpose |
| --- | --- | --- |
| `pitest` | default run, `Killed 10 (100%)` | `-Pweak`, `Killed 4 (40%)` below the 90 threshold |
| `archunit` | `ordersRespectLayers`, `ordersHaveNoCycles` | the same rules against `lab.bad`, asserted inside `rulesFailOnTheBadSample` |
| `jacoco-allure` | `clean verify allure:report` | running only `ShippingTest#light` drops coverage under 0.80 |
| `static-analysis-spotbugs-errorprone-checkstyle` | `clean verify` | `-Pbad-lint` (Checkstyle, SpotBugs) and `-Pbad-errorprone` (Error Prone) |
| `test-flakiness-quarantine` | `clean test` and `-Pquarantine` | `-Pretry-all`, because `brokenCurrencyRounding` always fails |

Exact output lines are listed in each folder's README.

## How to read it

Start with `pitest`, which shows why a coverage number alone is not enough, then `jacoco-allure` for the coverage gate. The other three are independent. Each folder is a standalone Maven project with its own `pom.xml`; run the commands from inside the folder, for example:

```
cd pitest
mvn -B test-compile org.pitest:pitest-maven:mutationCoverage
```

## Tools used

[PIT](https://pitest.org/) · [ArchUnit](https://www.archunit.org/) · [JaCoCo](https://www.jacoco.org/jacoco/) · [Allure Report](https://allurereport.org/) · [Error Prone](https://errorprone.info/) · [Checkstyle](https://checkstyle.org/) · [SpotBugs](https://spotbugs.github.io/) · [JUnit 5](https://junit.org/junit5/)

## License

MIT, see [`LICENSE`](./LICENSE).
