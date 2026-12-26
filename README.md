# RedCard

[بالعربية](README.ar.md)

- A home-screen widget that warns you louder each day you skip the gym: calm, then a yellow card, then a red card.
- One tap on "Went" and it goes quiet.
- Private: no internet permission, no account, no ads. Nothing leaves your phone.

## Download

**[Latest release](https://github.com/mohamdhashim/redcard-releases/releases/latest)**: under "Assets", download `RedCard-<version>.apk`. Ignore the two "Source code" files.

Needs Android 10 or newer.

## How it works

![RedCard on the home screen and in the app](img/phones.webp)

The widget counts the days since your last session, and gets louder the longer you stay away:

![A week off the gym, day by day: grey, light green, pale yellow, red, dark red, then green again](img/a-week-off.webp)

| Days since you went | The card | What it might say |
|---|---|---|
| 0 | green | "Done for today." · "Logged. Future you says thanks." |
| 1 and 2 | calm | "On track." · "Recovery counts." |
| 3 | yellow card | "Yellow card. Never miss twice." · "One more day = red. Go today." |
| 4 and 5 | red card | "Red card. Shoes on, 20 min counts." · "Bag by the door. Go." |
| 6 and on | dark red, and kind | "8 days. No guilt, just go for 20 min." · "Comeback starts with one session." |
| back after a red | green | "Comeback. Back in the game." |

- **Tap "Went"** on the widget, in the app, on the notification or on the Quick Settings tile: green at once. You have 5 seconds to undo.
- **Rest days count.** In the app, tap a day under "Last 30 days" to mark it "Went" or "Rest", or clear it.
- **Reminders:** up to 3 a day, before your gym time, never between 23:00 and 08:00. They stop once today is logged.
- **Red lock screen** (optional, off until you turn it on in Settings): from the red card on, your lock screen turns red with the day count, until you log.

### Pick your fighter

A fighter stands on your card. He gets stronger with every session you keep, and lets himself go when you skip: by day 10 he is a perfect ball. One session and he is back in shape. Prefer it plain? Choose "Just the card" in Settings.

**Kazu**, the ronin:

![Kazu's 15 moods, from waiting for your first day to a perfect ball on day 10, and how he grows over three months](img/kazu.webp)

**Layth** (ليث), the warrior-poet, with a falcon that eats along with him:

![Layth's 15 moods with a line of al-Mutanabbi for each, and how he grows over three months](img/layth.webp)

With Layth you can also turn on **Arabic verses by al-Mutanabbi** on the widget (Settings → "Arabic verse on the widget"). He answers each day with a line:

![Layth's widget on days 3, 5 and 8, and after a session, each with a verse](img/verses.webp)

## Install

1. Open the APK: from your browser's downloads, or tap it in the chat where you got it.
2. Android says it can't install apps from that source. Tap **Settings**, turn on **Allow from this source**, and go back.
3. Tap **Install**.

The names differ a little between phones. On Samsung the switch is under "Install unknown apps".

### Play Protect

Google Play Protect may warn that the app is unknown, or block it, because it doesn't come from the Play Store. Tap **More details**, then **Install anyway**. RedCard has no internet permission, so it can't send anything anywhere. You don't need to turn Play Protect off.

## First run

- Open RedCard. The **Set up** list on Today shows what is left to do, and each row goes away once it's done:
  - **Add the widget.** You can also long-press your home screen → Widgets → RedCard.
  - **Turn on reminders.**
  - **Set your gym time.** The reminders come before it. You can change it later in Settings.
  - **Keep reminders on time.** This lets RedCard run in the background, so battery saving can't silence it.
- After your next session, tap **Went**.

## Samsung, Xiaomi and other phones

Some phones stop apps in the background to save battery. Then reminders come late, or the widget doesn't change at midnight. If that happens:

- **Any phone:** Settings → Apps → RedCard → Battery → **Unrestricted**.
- **Samsung:** also take RedCard out of **Sleeping apps** and **Deep sleeping apps** (Settings → Battery and device care → Battery → Background usage limits).
- **Xiaomi, Redmi, POCO:** Battery saver → **No restrictions**, and turn on **Autostart**.
- **Other brands:** dontkillmyapp.com has the steps.

## Updates

RedCard can't check for updates itself: it has no internet permission, on purpose. Two ways to update:

**By hand.** Download the new APK from the same [link](https://github.com/mohamdhashim/redcard-releases/releases/latest) and install it over the old one. Your days and settings stay.

**Automatically, with Obtainium.** Obtainium is a free, open-source app that installs updates straight from GitHub.

1. Get Obtainium from [its releases page](https://github.com/ImranR98/Obtainium/releases) or from F-Droid.
2. Open it, tap **Add app**, and paste `https://github.com/mohamdhashim/redcard-releases`.
3. Tap **Add**. If RedCard is already installed, Obtainium finds it.

Obtainium checks for new versions in the background and tells you when one is out. Tap it to update.

## If the install fails

- **"App not installed"** or **"conflicts with an existing package":** another copy of RedCard, signed differently, is on the phone. Uninstall it first. That deletes its data.
- An older version can't be installed over a newer one.

## Privacy

RedCard has no internet permission, so it can't send anything anywhere. No accounts, no ads, no tracking, no Google services. Your days stay on your phone, and uninstalling the app deletes them.

## Licences

See [LICENSES.md](LICENSES.md).
