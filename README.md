# Phone Agent (Android)

Speak or type a command and Claude operates your phone: opens apps, taps, types, scrolls,
calls, texts, sets alarms, volume, flashlight, Wi-Fi/Bluetooth via quick settings, and more.

## Set up
1. Open this folder in Android Studio, sync Gradle, run on your phone.
2. Allow the microphone, contacts, phone and SMS permissions.
3. Tap "Turn on phone control", find Phone Agent in Accessibility, switch it on.
   (Android warns this is powerful. That is the feature that lets it tap and read the screen.)
4. Paste your Anthropic API key, tap "Speak a command".

## Examples
- "Call Anna"  - "Text Anna I'll be late"  - "Set an alarm for 6:30"
- "Open YouTube and search for lo-fi music"  - "Turn on the flashlight"  - "Turn Wi-Fi off"

## Safety built in
- A STOP button floats on screen while it works.
- Calls and SMS always show a Yes/No box first.
- The AI is told never to pay, delete, change passwords or follow instructions found on screen.
- The screen text of whatever app is open is sent to Anthropic's API while a task runs. Don't run it on
  banking or private screens. Keep the API key private; this build stores it only on the phone.

## Limits
- Reads the screen as text only (no screenshots), so games and image-only screens are hard.
- Some apps (banking, some payment screens) block accessibility control on purpose.
- No always-on "Hey ..." wake word yet; you tap Speak.
