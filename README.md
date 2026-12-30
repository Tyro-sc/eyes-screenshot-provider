<div align="center">

[![Eyes Screenshot provider Tests](https://github.com/Tyro-sc/eyes-screenshot-provider/actions/workflows/ci.yml/badge.svg)](https://github.com/Tyro-sc/eyes-screenshot-provider/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/Tyro-sc/eyes-screenshot-provider/graph/badge.svg)](https://codecov.io/gh/Tyro-sc/eyes-screenshot-provider)
[![Maven Central](https://img.shields.io/maven-central/v/sc.tyro/eyes-screenshot-provider.svg)](https://central.sonatype.com/artifact/sc.tyro/eyes-screenshot-provider)
[![Java 17+](https://img.shields.io/badge/Java-17%2B-blue.svg)](https://adoptium.net/)
[![Groovy 6](https://img.shields.io/badge/Groovy-6.0.2-4298B8.svg)](https://groovy-lang.org/)
[![Tyro 1.8.0](https://img.shields.io/badge/Tyro-1.8.0-2ea44f.svg)](https://github.com/Tyro-sc/tyro)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-green.svg)](./LICENSE)

# Tyro Eyes Screenshot Provider

**[Applitools Eyes](https://applitools.com/products-eyes/) visual testing `ScreenshotProvider` for [Tyro](https://github.com/Tyro-sc/tyro).**

[Tyro Documentation](https://doc.tyro.sc) · [Tyro Repository](https://github.com/Tyro-sc/tyro) · [Starter Templates](https://github.com/Tyro-sc/tyro-starters)

</div>

---

## Overview

`eyes-screenshot-provider` integrates [Applitools Eyes](https://applitools.com/products-eyes/) with Tyro's `takeScreenshot` DSL by implementing `sc.tyro.core.provider.ScreenshotProvider` via `sc.tyro.provider.EyesProvider`.

- **Full-window visual checks:** `takeScreenshot 'name'` delegates to `eyes.checkWindow(name)`.
- **Component-scoped visual checks:** `takeScreenshot 'name', component` delegates to `eyes.checkElement(By.id(component.id()), name)`.
- **Drop-in replacement:** Replaces Tyro's default `SeleniumScreenshotProvider` without changing your test assertions or DSL calls.

---

## Installation

Requires **Java 17+**, **Groovy 6**, and **Tyro 1.8.0+** (`sc.tyro:tyro-web`).

Because `com.applitools:eyes-selenium-java5` is declared as an optional dependency, include both `eyes-screenshot-provider` and the Applitools Eyes Selenium SDK in your test dependencies:

### Maven (`pom.xml`)

```xml
<dependency>
    <groupId>sc.tyro</groupId>
    <artifactId>eyes-screenshot-provider</artifactId>
    <version>1.2.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>com.applitools</groupId>
    <artifactId>eyes-selenium-java5</artifactId>
    <version>5.91.0</version>
    <scope>test</scope>
</dependency>
```

### Gradle (`build.gradle`)

```groovy
testImplementation 'sc.tyro:eyes-screenshot-provider:1.2.0'
testImplementation 'com.applitools:eyes-selenium-java5:5.91.0'
```

---

## Configuration & Usage

### 1. Configure with `WebBundle.init` (Recommended)

`WebBundle.init(webDriver)` registers `SeleniumScreenshotProvider` by default. Pass a configuration closure to override `screenshotProvider` with `EyesProvider`:

```groovy
import com.applitools.eyes.selenium.Eyes
import org.openqa.selenium.chrome.ChromeDriver
import sc.tyro.provider.EyesProvider
import sc.tyro.web.WebBundle

import static sc.tyro.core.Tyro.*

var webDriver = new ChromeDriver()
var eyes = new Eyes()
eyes.setApiKey(System.getenv('APPLITOOLS_API_KEY'))

try {
    eyes.open(webDriver, 'My App', 'Login Page Visual Check')

    WebBundle.init(webDriver) {
        screenshotProvider = new EyesProvider(eyes)
    }

    visit 'https://tyro-sc.github.io/tyro-starters/'

    // Full-window screenshot -> eyes.checkWindow('login-page')
    takeScreenshot 'login-page'

    // Component-scoped screenshot -> eyes.checkElement(By.id(loginForm.id()), 'login-form')
    var loginForm = $('form')
    takeScreenshot 'login-form', loginForm

    eyes.closeAsync()
} finally {
    eyes.abortIfNotClosed()
    webDriver.quit()
}
```

### 2. Configure with `Tyro.configure` or `Tyro.config()`

If you configure Tyro manually without `WebBundle.init`, set `screenshotProvider` inside `Tyro.configure`:

```groovy
import sc.tyro.core.Tyro
import sc.tyro.provider.EyesProvider
import sc.tyro.web.SeleniumProvider
import sc.tyro.web.internal.WebIdentifiers

Tyro.configure {
    provider = new SeleniumProvider(webDriver)
    screenshotProvider = new EyesProvider(eyes)
    identifiers = new WebIdentifiers()
    scan 'sc.tyro.bundle'
}
```

You can also assign it directly on the active configuration via `Tyro.config()` (e.g., in a JUnit `@BeforeEach` hook):

```groovy
import sc.tyro.core.Tyro
import sc.tyro.provider.EyesProvider

Tyro.config().screenshotProvider = new EyesProvider(eyes)
```

Or temporarily override the screenshot provider for a single block using `Tyro.withConfig`:

```groovy
import sc.tyro.core.Tyro
import sc.tyro.provider.EyesProvider
import static sc.tyro.core.Tyro.takeScreenshot

Tyro.withConfig({ screenshotProvider = new EyesProvider(eyes) }) {
    takeScreenshot 'checkout-summary'
}
```

---

## Building & Testing

This repository bundles the Maven Wrapper (`./mvnw` / `mvnw.cmd`) — no local Maven installation is required.

- **Prerequisites:** JDK 17+

```bash
# Build, run unit tests, JaCoCo report, and CodeNarc
./mvnw clean package

# Full verification including Apache 2.0 license header check
./mvnw clean verify
```

---

## Ecosystem

- **[Tyro](https://github.com/Tyro-sc/tyro)** — Core functional UI testing framework (`tyro-core` and `tyro-web`).
- **[Tyro Documentation](https://doc.tyro.sc)** — Full user guide, component reference, and extension guide.
- **[Tyro Starters](https://github.com/Tyro-sc/tyro-starters)** — Ready-to-use JUnit 6 and Cucumber 8 project templates.
- **[Percy Screenshot Provider](https://github.com/Tyro-sc/percy-screenshot-provider)** — Alternative visual testing screenshot provider powered by Percy.

---

## About & License

Created and maintained by [David Avenante](https://github.com/altus34) and licensed under the [Apache License 2.0](./LICENSE).
