# VoicePilot

**Status: In development** — source audited, fixed and locally tested (25 Dec 2026); Android APK build and on-device test still to come. Not live yet.

Android-first voice assistant built with Expo / React Native. It listens while the app is open on screen (foreground only — no background or screen-off listening, and it does not replace the system assistant).

## What it does

- Tap-to-talk and typed requests, with spoken replies (phone text-to-speech) and an optional foreground wake phrase while the app is open.
- Built-in commands: time, date, battery, weather, alarm, timer, reminder, notes, flashlight, open apps/settings, dialer/SMS prefill (never auto-calls or auto-sends), web search, calculator and location.
- Confirmation on screen before consequential actions (call, SMS, alarm, opening apps/settings).
- Quick Settings tile and home-screen widget that ask before turning the microphone on; auto-listen is off by default.
- Notes, reminders and history stored on-device, with clear/delete controls.
- Optional AI answers for general questions: Gemini (default) or an OpenAI-compatible provider, selectable in Settings. The API key is entered in the app only and stored in the phone's secure keystore — never in code, chat or this repository.

## Next steps

1. EAS preview APK build on the owner's Expo account.
2. Install and test on a Galaxy A32 (microphone, notifications, tile/widget, voice commands).
3. Cross-device compatibility over time: broaden beyond the first Android phone to other mobile devices and laptops (web/desktop), keeping the same voice commands, confirmations and privacy rules on each platform.
4. Planned later: contact lookup by name, weather forecast, encrypted local storage.

## About Sterling Technologies

Sterling Technologies is an innovative technology company specialising in AI engineering, intelligent automation, technology education, and technology consultancy.

*Engineering Intelligence. Empowering Innovation.*
