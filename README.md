# MEAYAR (معيار) — Android Jetpack Compose

### A unified, refined design system for every service — inspired by the Syrian visual identity.

<p align="center">
  <img src="etc/thumbnail.png" alt="MEAYAR Android" width="800" />
</p>

<p align="center">
  <a href="https://meayar.sy"><img src="https://img.shields.io/badge/Docs-meayar.sy-094239.svg" alt="Documentation" /></a>
  <a href="https://developer.android.com"><img src="https://img.shields.io/badge/Platform-Android%2024%2B-brightgreen.svg" alt="Platform" /></a>
  <a href="https://developer.android.com/jetpack/compose"><img src="https://img.shields.io/badge/Jetpack%20Compose-BOM%202024.09-blue.svg" alt="Compose" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
</p>

**MEAYAR (معيار)** is a production-grade, plug-and-play **Android Jetpack Compose** design system library inspired by the Syrian visual identity—built with RTL-first layouts, bundled Arabic typography, and accessible components.

> 📖 **Full Documentation:** Visit **[meayar.sy](https://meayar.sy)** for complete component guides, interactive previews, and design tokens.

---

## 📱 Screenshots

<p align="center">
  <img src="etc/screenshots/health_portal_pixel_xl.png" width="19%" alt="Health Service Portal" />
  <img src="etc/screenshots/catalog_overview_pixel_xl.png" width="19%" alt="Catalog Overview" />
  <img src="etc/screenshots/buttons_tags_pixel_xl.png" width="19%" alt="Buttons and Tags" />
  <img src="etc/screenshots/foundations_pixel_xl.png" width="19%" alt="Design Foundations" />
  <img src="etc/screenshots/digital_identity_auth_pixel_xl.png" width="19%" alt="Digital Identity Auth" />
</p>

---

## 🚀 Installation

### 1. Add the repository to `settings.gradle.kts`
```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

### 2. Add the dependency to your app's `build.gradle.kts` (or `build.gradle`)
```kotlin
dependencies {
    implementation("com.devlomi:MeayarAndroid:1.0.0")
}
```

---

## 🌟 Quick Start

Wrap your application or screen in `MeayarTheme`:

```kotlin
import com.devlomi.meayar.theme.MeayarTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MeayarTheme {
                // Your app screens here
            }
        }
    }
}
```

---

## 🎨 Two Ways to Use MEAYAR

MEAYAR supports **both** gradual adoption on existing Material 3 screens and building directly with dedicated `Meayar*` components. You can mix both approaches freely in the same screen.

### 1. Wrap with `MeayarTheme` (Zero-Migration Material 3 Upgrade)
Already have an app built with standard Jetpack Compose Material 3 components? Just wrap your root UI (or any screen) with `MeayarTheme`:

- **Automatic Color Bridging:** `MeayarTheme` maps MEAYAR's light and dark palettes (`lightMeayarColors()` / `darkMeayarColors()`) into `MaterialTheme.colorScheme` (Syrian Pine Green `#094239` as `primary`, surface/background/error/outline tokens).
- **Automatic Typography Bridging:** Every `MaterialTheme.typography` scale (`displayLarge` through `labelSmall`) is wired to MEAYAR's bundled typography, so all standard `Text()` composables adopt the type scale automatically.
- **Dark Mode Included:** Supports `MeayarTheme(darkTheme = isSystemInDarkTheme())` out of the box.

```kotlin
import androidx.compose.material3.*
import com.devlomi.meayar.theme.MeayarTheme

MeayarTheme {
    // Standard Material 3 components automatically adopt MEAYAR colors & typography!
    Column(verticalArrangement = Arrangement.spacedBy(12.dp)) {
        Text(
            text = "بوابة الخدمات",
            style = MaterialTheme.typography.headlineMedium
        )
        OutlinedTextField(
            value = query,
            onValueChange = { query = it },
            label = { Text("ابحث عن خدمة") }
        )
        Button(onClick = { /* ... */ }) {
            Text("متابعة")
        }
    }
}
```

### 2. Use `Meayar*` Components (Full Design System Fidelity)
For specialized components, fine-grained variants, and UI patterns beyond standard Material 3, use the `Meayar*` composables directly (inside `MeayarTheme`):

- **Expanded Variants & Sizes:** e.g., `MeayarButton` supports `Primary`, `Secondary`, `Outlined`, `Ghost`, and `Destructive` across 5 sizes (`XL`, `LG`, `MD`, `SM`, `XS`) plus built-in `loading` states.
- **Domain-Ready Components:** `MeayarTextField` (`isMandatory`, helper/error states), `MeayarDatePicker` & `MeayarCalendar` (Gregorian + Hijri), `MeayarOtpInput`, `MeayarFileUpload`, `MeayarAccessibilityToolbar`, `MeayarServiceCard`, `MeayarStepper`, `MeayarNavigationDrawer`, and more.
- **Direct Design Tokens:** Access `MeayarTheme.colors`, `MeayarTheme.typography`, and `MeayarTheme.shapes` when building custom composables.

```kotlin
import com.devlomi.meayar.components.*
import com.devlomi.meayar.theme.MeayarTheme

MeayarTheme {
    Column(verticalArrangement = Arrangement.spacedBy(12.dp)) {
        MeayarTextField(
            value = nationalId,
            onValueChange = { nationalId = it },
            label = "الرقم الوطني",
            placeholder = "أدخل الرقم الوطني...",
            isMandatory = true
        )

        MeayarButton(
            onClick = { /* ... */ },
            variant = MeayarButtonVariant.Primary, // Primary, Secondary, Outlined, Ghost, Destructive
            size = MeayarButtonSize.MD,            // XL, LG, MD, SM, XS
            loading = isSubmitting
        ) {
            Text("حفظ ومتابعة")
        }
    }
}
```

---

## 📅 Calendar & Date Picker (Gregorian + Hijri)

The library provides both inline calendar views (`MeayarCalendar`) and modal date-picker fields (`MeayarDatePicker`) with support for **Gregorian** and **Islamic Hijri (هجري)** calendars:

```kotlin
// Gregorian Date Picker
MeayarDatePicker(
    selectedDateMillis = selectedMillis,
    onDateSelected = { newMillis -> selectedMillis = newMillis },
    label = "تاريخ الميلاد (ميلادي)",
    calendarType = MeayarCalendarType.Gregorian
)

// Hijri Date Picker (Native ICU Calculations)
MeayarDatePicker(
    selectedDateMillis = selectedHijriMillis,
    onDateSelected = { newMillis -> selectedHijriMillis = newMillis },
    label = "تاريخ الطلب (هجري)",
    calendarType = MeayarCalendarType.Hijri
)
```

---

## 🛠 Features & Capabilities

* **Syrian-Inspired Color Palette:** Syrian Pine Green (`#094239`), Syrian Gold (`#B8A678`), neutral surfaces, semantic status colors, and full dark theme support.
* **Auto-RTL Layouts:** Text fields, pagination, stepper, drawers, and buttons automatically adapt chevrons and alignments for Arabic RTL and English LTR layouts.
* **Bundled Typography:** Embedded Arabic fonts (Regular, Medium, Bold) with no manual font setup required.
* **Tree-Shaken Iconography:** 25+ `MeayarIcons` built as lazy `ImageVector` instances—unused icons are stripped from your APK by R8.
* **Localizable Parameters:** All visible labels and accessibility `contentDescription` strings accept customizable parameters with sensible defaults.
* **ProGuard / R8 Ready:** Ships with built-in `consumer-rules.pro` for release builds with minification.

---

## 📖 Documentation

For the full component catalog, design tokens, and usage guidelines, visit **[meayar.sy](https://meayar.sy)**.

---

## 📄 License

Licensed under the [MIT License](LICENSE).
