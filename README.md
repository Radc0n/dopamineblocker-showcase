<p align="center">
  <img src="assets/icon.png" width="96" alt="DopamineBlocker app icon" />
</p>

<h1 align="center">DopamineBlocker</h1>

<p align="center">
  An iOS focus app that strips algorithmic feeds out of Instagram and YouTube, locks distracting apps with Screen Time, and guards mornings and gym sessions.
</p>

> **Showcase repository:** This repository contains only the README and screenshots. The source code is private.
>
> DopamineBlocker is an independent project and is not affiliated with, endorsed by, or connected to Instagram, Meta, YouTube, Google, or Spotify.

DopamineBlocker, Instagram ve YouTube'u Reels, Shorts, Keşfet ve önerilen içerikler olmadan kullanmayı sağlayan yerel bir iOS uygulamasıdır. Screen Time kilitleri, konum doğrulamalı spor salonu müzik kilidi ve 30 dakikalık sabah uyanış penceresi ile telefon kullanımını bilinçli sınırlarda tutar. Tüm ayarlar, sayaçlar ve kayıtlı konumlar yalnızca cihazda saklanır.

## Screenshots

<p align="center">
  <img src="screenshots/01-home.png" width="200" alt="DopamineBlocker home dashboard with daily counters and app lock" />
  <img src="screenshots/02-wake.png" width="200" alt="Morning wake-up lock screen showing active 30-minute countdown" />
  <img src="screenshots/03-music.png" width="200" alt="Music gym lock screen with location verification and commute pledge" />
  <img src="screenshots/04-settings.png" width="200" alt="Settings hub with filter toggles, quick-open limits, and wake schedule" />
</p>

*System-drawn Screen Time shield overlays (shown by iOS when opening a locked app) only render on physical devices and are omitted from simulator screenshots.*

## Features

- **Filtered Instagram and YouTube views:** Opens both platforms in separate in-app web containers with isolated session storage, hiding discovery feeds, short-form video tabs, and promoted or suggested items while preserving messages, stories, subscriptions, search, and individual links shared with you.
- **Independent Screen Time lock groups:** Maintains separate `ManagedSettings` stores for social media, music apps, and the morning lock so each guardrail toggles and expires without interfering with the others.
- **Controlled escape hatches:** Includes a once-per-calendar-day 10-minute post mode from the home screen and configurable short quick-open passes from the lock shield (default 2 minutes, 2-hour cooldown), automatically re-locked when time expires.
- **Geofenced gym music lock and pledge:** Locks Spotify and the native YouTube app until a one-shot location check confirms you are within 150 m of your saved gym and at least 500 m from home (unlocking for 150 minutes), backed by a 24-hour cooldown on location edits and a once-every-two-days 15-minute commute pledge.
- **Morning wake-up lock:** Locks non-essential apps starting at a chosen morning hour (default 06:00) until you tap to begin a fixed 30-minute quiet window, with an automatic latest-release failsafe (default 12:00) so the device never stays stuck locked.
- **Optional self-hosted YouTube summaries:** Requests concise, standard, or detailed summaries from a user-configured server, jumps directly to timestamps in the video player, supports follow-up Q&A, and saves bookmarked summaries locally for offline reading with Keychain token storage.
- **On-device privacy and versioned filter metadata:** Daily block counters, saved places, and lock state remain local in an App Group, while filter metadata can be updated remotely by version without shipping a new app binary.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| App & UI | Swift 5.0, SwiftUI (iOS 17.0+, iPhone) |
| Screen Time | FamilyControls, ManagedSettings, ManagedSettingsUI, DeviceActivity |
| App Extensions | `ShieldConfiguration`, `ShieldAction`, `ActivityMonitor` |
| Web & Device | WebKit (`WKWebView`), CoreLocation, UserNotifications, Security (Keychain) |
| Build & Tooling | XcodeGen (`project.yml`), Fastlane |
| Filter Tests | Node.js test runner, `jsdom` (`^26.0.0`) |

## How It Works

```mermaid
flowchart LR
    A["Locked Native App"] -->|iOS Shield| B["ShieldConfiguration & ShieldAction"]
    B -->|Local Notification| C["DopamineBlocker App"]
    C -->|Filtered WebView| D["Focused Social / Video View"]
    C -->|Schedules & State| E["App Group Storage"]
    F["ActivityMonitor Extension"] <--> E
    F -->|Re-applies Shield| A
```

Because iOS does not allow third-party apps to modify or filter inside another installed app, DopamineBlocker splits enforcement across two layers. Screen Time extensions intercept launches of locked native apps and present system-drawn shield overlays tailored to each lock group:

- **Instagram shield:** Offers a primary button to open the filtered in-app view and a secondary quick-open button (when enabled and off cooldown) that temporarily lifts the lock for a few minutes.
- **Spotify and YouTube shields:** Spotify's shield prompts a one-shot gym location check, while the native YouTube shield routes you into the filtered in-app YouTube view.
- **Morning wake-up shield:** Replaces all other shields for non-exempt apps during the morning window with a single wake-up button; once tapped, it displays the unlock time until the 30-minute window ends.

Since extensions cannot open the host app directly, primary shield actions post a local notification and record a pending route in the shared App Group so tapping through lands straight in the right screen. Inside the filtered web views, navigation guards and lightweight DOM filtering run at document start without relying on brittle generated class names, and the filtering logic is verified offline against simulated DOM fixtures using `jsdom`.

Timed unlocks present an OS constraint: `DeviceActivitySchedule` rejects intervals shorter than 15 minutes, yet quick-open passes and post mode are shorter. To re-lock accurately even when the app is closed, the scheduler pads short intervals past the minimum window and sets `warningTime` so `intervalWillEndWarning` fires at the exact target minute and restores the shield. All cooldowns, location edit delays, and unlock timestamps also guard against backward clock adjustments.

The morning wake-up lock avoids background timers, location polling, or persistent tasks to keep battery impact negligible. A repeating daily `DeviceActivity` schedule marks the morning bounds, a one-shot schedule ends the 30-minute post-wake window, and the active phase is always recomputed from wall-clock time on launch or shield interaction so a missed extension callback still clears expired locks cleanly.

## Development

- **Started:** 9 December 2026
- **Platforms:** iOS 17+ (iPhone)
- **Status:** In active development, not publicly released yet

## License

© 2026 Alp. All rights reserved.
