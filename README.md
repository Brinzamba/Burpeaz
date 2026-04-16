# Burpeez Notification Listener Service

Android background service module for passively aggregating delivery
order opportunities from all four major platforms — no platform API required.

---

## Architecture

```
StatusBarNotification (from Android OS)
         │
         ▼
BurpeezNotificationListenerService
         │
         ├──► ParserRegistry  ──► DoorDashParser
         │                    ──► UberEatsParser
         │                    ──► InstacartParser
         │                    ──► GrubHubParser
         │
         ├──► CompositeScorer  ──► OrderMetrics (score 0–100)
         │
         ├──► OrderRepository  ──► .jsonl files (Stats / History)
         │
         └──► BurpeezAlertManager ──► Smart Alert (if score ≥ threshold)
```

---

## Files

| File | Purpose |
|---|---|
| `model/OrderData.kt` | Core data models: OrderData, Platform, AlertPriority |
| `parser/PlatformParsers.kt` | Per-platform notification parsing (DoorDash, Uber Eats, Instacart, GrubHub) |
| `scorer/CompositeScorer.kt` | 0–100 composite scoring engine with breakdown |
| `BurpeezNotificationListenerService.kt` | Main Android NotificationListenerService |
| `BurpeezAlertManager.kt` | Smart Alert notification composition + firing |
| `BurpeezPreferences.kt` | Driver-configurable settings (thresholds, toggles, ratings) |
| `storage/OrderRepository.kt` | Local JSONL persistence + stats aggregation |
| `BurpeezServiceTest.kt` | Unit tests for parsers and scorer |

---

## Setup

### 1. Add to AndroidManifest.xml

```xml
<service
    android:name=".service.BurpeezNotificationListenerService"
    android:label="@string/burpeez_notification_service_label"
    android:permission="android.permission.BIND_NOTIFICATION_LISTENER_SERVICE"
    android:exported="true">
    <intent-filter>
        <action android:name="android.service.notification.NotificationListenerService" />
    </intent-filter>
</service>
```

### 2. Request Permission on First Launch

```kotlin
fun isNotificationAccessGranted(context: Context): Boolean {
    val enabled = Settings.Secure.getString(
        context.contentResolver, "enabled_notification_listeners"
    )
    return enabled?.contains(context.packageName) == true
}

// In your onboarding Activity:
if (!isNotificationAccessGranted(this)) {
    startActivity(Intent("android.settings.ACTION_NOTIFICATION_LISTENER_SETTINGS"))
}
```

### 3. Add Dependencies (build.gradle)

```kotlin
dependencies {
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")

    // For production: replace manual JSON with Gson or Moshi
    implementation("com.google.code.gson:gson:2.10.1")

    // For production: replace JSONL storage with Room
    implementation("androidx.room:room-runtime:2.6.1")
    kapt("androidx.room:room-compiler:2.6.1")

    testImplementation("junit:junit:4.13.2")
}
```

---

## Composite Score Breakdown

| Dimension | Max Points | Signal |
|---|---|---|
| Earnings Score | 40 | Raw payout + payout/mile |
| Efficiency Score | 30 | Payout/minute + estimated $/hr |
| Demand Score | 20 | Surge/boost multiplier active |
| Platform Bonus | 10 | Driver's current rating × platform |
| **Total** | **100** | |

**Alert thresholds (driver-configurable):**
- 🔥 CRITICAL (80+) — Vibrate + heads-up notification
- ✅ HIGH (65–79)    — Standard notification
- ⚡ MEDIUM (45–64)  — Silent notification
- ⬇ LOW (<45)       — No alert (saved to history only)

---

## Package Names Monitored

| Platform | Package |
|---|---|
| DoorDash | `com.doordash.driverapp` |
| Uber Eats | `com.ubercab.driver` |
| Instacart | `com.instacart.shopper` |
| GrubHub | `com.grubhub.driver` |

The service reads **only** these four packages. All other notifications
are ignored at the first line of `onNotificationPosted()`.

---

## Privacy Notes

- No notification content is sent off-device
- Only notifications from the four known driver app packages are parsed
- All data is stored locally in `context.filesDir/burpeez_orders/`
- Files are pruned automatically after 90 days
- The service never reads SMS, email, or any non-delivery notifications

---

## Production TODOs

- [ ] Replace JSONL storage with Room database
- [ ] Replace manual JSON serialization with Moshi/Gson
- [ ] Add Hilt dependency injection
- [ ] Add notification parser version flags for platform UI update resilience
- [ ] Add Firebase Analytics events for scorer calibration
- [ ] Implement worker thread for OrderRepository writes (currently on coroutine Default dispatcher)
- [ ] Add parser test coverage for edge cases (partial notifications, truncated text)
