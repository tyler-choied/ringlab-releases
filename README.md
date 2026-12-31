# RingLab

A lightweight, customizable battery ring for Android phones with a centered punch-hole camera. Developed and tested initially for the Samsung Galaxy S24 Ultra.

**Latest release: [v0.1.13](https://github.com/tyler-choied/ringlab-releases/releases/tag/v0.1.13)**

[Download the latest APK](https://github.com/tyler-choied/ringlab-releases/releases/latest) · Existing users: tap **Check for updates** in the app.

## Interface

![RingLab v0.1.13 English interface preview: full settings, color palette and dark theme](ringlab-ui-preview-v0.1.13.png)

Illustrated preview based on the app's current interface, not a device screenshot. RingLab offers English and Korean in the app; this repository and its previews are published in English.

## Features

- Camera-hole center detection with manual radius adjustment. Drag or pinch the preview to resize; disable auto-detection to move the ring.
- Adjustable ring thickness, position, gap and clockwise/counterclockwise direction.
- Three draggable color anchors for battery percentage thresholds, smooth color interpolation, an HSV palette and direct HEX entry.
- Independent charging color. The settings preview follows the real battery and charging state; test values affect only the preview.
- The camera ring has no battery-level animation; its colors and fill update immediately.
- Light and dark themes, and in-app updates from GitHub Releases.

## v0.1.13 — Ring recovery

- If the display-over-other-apps permission becomes unavailable, RingLab now hides the ring and waits instead of stopping. The ring returns when the permission does, or on returning to portrait if the screen is in landscape.
- The ring restarts after an app update without opening RingLab, when Android allows it.
- **Ring stop log** records when the permission was blocked and restored, and for how long.
- Waiting relies on Android's permission-change notification plus the existing screen and battery checks. There is no polling, wake lock or new permission.
- Recovery on a physical device still requires confirmation.

## v0.1.12 — Ring stop log

- **Ring stop log** lists when the ring service started, stopped or failed to start, with the reason when it is known.
- It also shows the app exit history kept by Android, which can include stops from before this update.
- The log stays on the device and holds the latest 200 ring events. **Copy** places it on the clipboard; nothing is sent automatically.
- This release only adds diagnostics. Ring display, restart behavior, AOD, OLED protection and permissions are unchanged. Apps that block overlays can hide the ring without a log entry.

## v0.1.11 — Live settings preview

- The ring in **Shape & position** now shows the real battery level and updates while the settings screen is open.
- Connecting or disconnecting a charger changes the preview between the battery-level color and the charging color.
- **Battery level test** and **Test charging** hold the test value until one second after you let go, then ease back to the real battery. Animation is skipped when Android animations are turned off.
- The camera ring, AOD rendering, OLED protection and update verification are unchanged.

## v0.1.10 — Brighter OLED protection

- **OLED protection** is enabled by default and can be switched off in Behavior for visual comparison.
- Normal display: illuminate three of four logical-pixel groups (75% coverage), resting one group every 30 seconds; draw alpha 179/255 (about 70%).
- AOD: illuminate one of two checkerboard groups (50% coverage) and alternate every 60 seconds; draw alpha 128/255 (about 50%).
- The ring center, radius, colors, direction and battery indication are unchanged. Masked pixels are transparent, not black; the settings editor preview remains unmasked.
- No wake-up alarms, wake locks, or animation loop. Rotation is best-effort while the system allows rendering; suspended AOD may retain a phase longer than planned.
- Logical-pixel masks are not direct physical subpixel control. Display scaling, underlying content and panel processing can affect the result. These experimental settings do not guarantee burn-in prevention or a measured OLED lifetime improvement.
- Turning the toggle off restores the previous renderer's appearance and stops mask updates.

## v0.1.8 — AOD setup and update recovery

- Native Always On Display and the lock screen were confirmed working on the developer's Galaxy S24 Ultra with the v0.1.7 accessibility overlay. Other device and firmware combinations may restrict overlays.
- The **Set up AOD access** button provides two shortcuts: Android accessibility settings and, on Android 13 or later, RingLab's app information page. The setup button hides once the optional service is connected successfully.
- The service draws a non-touchable visual indicator only. It does not subscribe to accessibility events, retrieve window content, perform gestures, or request a wake lock. System permissions remain entirely user-controlled.
- The normal overlay remains available when the optional service is not connected or cannot attach. Turning off the AOD option restores the normal overlay.
- **AOD renderer** and **Last AOD** report display phase, window attachment, window visibility and draw status. These diagnostics do not themselves establish physical display visibility.
- Downloads and transient verification failures now retry up to three times with delays of 3, 6 and 12 seconds. Each retry downloads a fresh temporary APK and checks release metadata again. Package identity, signature, version, HTTPS and all integrity checks remain enforced; security mismatches stop installation.

### AOD setup

1. Enable the device's native Always On Display and choose continuous display.
2. In RingLab, turn on **Show on AOD**, then select **Set up AOD access**.
3. Open **Accessibility settings** and enable **RingLab visual battery ring**. If your system hides or restricts it, use the **App info** shortcut to review Android's restricted-settings notice. Only grant sensitive permissions to applications you trust.
4. Return to RingLab and confirm **AOD renderer: Accessibility overlay**. Lock the phone and observe the native AOD.

RingLab does not simulate AOD or force the display to stay awake. The optional accessibility provider and AOD setup flow introduced in v0.1.7–0.1.8 are retained.

## Installation and updates

- Android 11 or later. Install the APK from the latest release, and grant the display-over-other-apps permission. Disable other battery-ring apps to avoid overlay conflicts.
- To update, use **Check for updates** in RingLab. Existing installations and settings are preserved when the APK is signed with the same key and has a higher version code.
- The updater verifies the download's size, SHA-256, Android package identity, version and signing certificate. Since v0.1.6 it can also fall back to release metadata in `update.json` and report the failed update stage.

## Validation

- APK compiled with Android SDK 36 and Kotlin; signature verified against the previous release.
- Automated tests cover geometry, color interpolation and anchor ordering, version validation, bounded retry policy, AOD display-state policy, renderer selection, mask coverage, phase scheduling, mode changes and delayed callbacks.
- Native AOD and lock-screen display were reported working on a Galaxy S24 Ultra with v0.1.7; v0.1.10 OLED mask visibility, actual AOD phase rotation, display scaling, other devices and long-duration battery consumption still require physical-device testing.

## Release process

Every release increments the version, uses the existing private signing key, verifies the signed APK, and publishes both the APK and its matching `update.json` manifest. The English README and illustrated English UI preview are refreshed to match the current app. Every release uses a new, versioned image filename (`ringlab-ui-preview-vX.Y.Z.png`), never a reused preview URL. The same image is also attached to that release. Verify the actual version label and current controls in the rendered GitHub README and release preview, not just the image alt text. Both must match the signed APK version before the release is considered complete. The signing key is never published.
