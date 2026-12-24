# Selenium + Java — Saucedemo

![CI](../../actions/workflows/ci.yml/badge.svg)

End-to-end UI tests for [saucedemo.com](https://www.saucedemo.com) using the classic Page Object Model pattern, with a layer of methods on top. Reports are generated with Maven Surefire and published to GitHub Pages on every push to `main`.

## What it validates

| Suite | Tests | Scenarios |
|-------|-------|-----------|
| **Login** | 8 | Standard user login + logout; locked-out user sees error message; wrong password shows error; all 5 accepted users can add an item to the cart |
| **Checkout** | 4 | Two-item checkout completes with confirmation; inventory sorted low-to-high; cart persists across page navigation; reset app state clears the cart badge |

## How it is built

The tests never touch a selector. Each layer has one job:

| Layer | Folder | Job |
|-------|--------|-----|
| **Pages** | `src/main/java/pages/` | The locators and basic actions of one screen |
| **Methods** | `src/test/java/methods/` | What the user does and what we check, in the words of the shop |
| **Context** | `src/test/java/contexts/` | `UiContext`, with the driver, the pages and the accounts |
| **Tests** | `src/test/java/tests/` | JUnit 5 tests that call methods. `BaseUiTest` opens and closes the browser |

The [Playwright](https://github.com/mcello23/playwright-example), [Cypress](https://github.com/mcello23/cypress-typescript-example), [Cypress + Cucumber](https://github.com/mcello23/cypress-with-cucumber-example), [Selenium + JUnit 5](https://github.com/mcello23/selenium-java-example) and [Selenium + TestNG](https://github.com/mcello23/selenium-java-testng-example) starters share these layers, so you can compare the same test in each of them.

## Stack

- Java 17
- Selenium WebDriver 4
- JUnit 5
- WebDriverManager (auto-manages chromedriver)
- Maven Surefire HTML report
- Allure (results exported for optional post-processing)
- GitHub Actions + GitHub Pages

## Prerequisites

- Java 17+
- Maven 3.8+
- Google Chrome (for headless CI runs Chrome is launched automatically)

## Install

No extra install step — Maven downloads all dependencies on first run.

## Run

```bash
# Run all tests (headless by default)
mvn clean test

# Run with visible browser
mvn clean test -Dheadless=false

# Run against a different URL (-Dpassword changes the password)
mvn clean test -DbaseUrl=https://www.saucedemo.com/

# Generate Surefire HTML report after tests
mvn surefire-report:report-only
```

Open `target/site/surefire-report.html` to view the report locally.

## Project structure

```
selenium-java/
├── src/main/java/
│   ├── pages/
│   │   ├── BasePage.java        # Shared waits and utilities
│   │   ├── LoginPage.java
│   │   ├── ProductsPage.java
│   │   ├── CartPage.java
│   │   └── CheckoutPage.java
│   └── utils/
│       ├── Config.java          # Base URL and password, from -D properties
│       └── DriverFactory.java   # Chrome, headless by default
├── src/test/java/
│   ├── contexts/
│   │   └── UiContext.java       # Driver, pages and accounts
│   ├── methods/                 # Auth, Inventory, Cart, Checkout
│   └── tests/
│       ├── BaseUiTest.java      # Browser setup, teardown and final screenshot
│       ├── LoginTests.java
│       └── CheckoutTests.java
├── pom.xml
└── .github/workflows/ci.yml
```

## CI / GitHub Pages

Every push to `main` and every pull request runs the full suite in headless Chrome. The Surefire HTML report is deployed to GitHub Pages automatically on `main` pushes. Raw test artifacts (surefire XML, allure results) are uploaded on every run.
