# Buteyko Practice

A Buteyko breathing practice timer that installs like an app on Windows, Android, iPhone and iPad. Each person signs in with their own Google account and their history is saved to a file in their own Google Drive, so it syncs across their devices. There is no server and you never see anyone's data.

## What's in the folder

| File | Purpose |
|---|---|
| index.html | The app |
| config.js | The one line you edit: your Google client ID |
| sw.js | Makes the app work offline. Bump VERSION when you change files |
| manifest.webmanifest, icon-*.png | Lets it install as an app with its own icon |
| privacy.html | Privacy policy page, required by Google's sign-in screen |


## Optional: lock apps until practice is done (Android)

The app can tell an automation app on the phone that a practice has been saved. This is off unless an unlock link is entered, and it only affects the device it's entered on.

1. Install **MacroDroid** from the Play Store. The free version allows 5 macros, and this uses 3.
2. **Macro 1, Practice done**
   - Trigger: Connectivity > Webhook (URL). Set the identifier to `buteyko-done` and copy the full link it shows (`https://trigger.macrodroid.com/.../buteyko-done`).
   - Action: Variables > Set variable. Create a global boolean `practice_done` and set it to True.
3. **Macro 2, Morning reset**
   - Trigger: Date/Time > Day/Time trigger, every day at 03:00.
   - Action: set `practice_done` to False.
4. **Macro 3, Lock**
   - Trigger: Applications > Application launched/closed, set to Launched, and select the apps to lock (for example Facebook, Instagram, YouTube).
   - Actions: Applications > Launch home screen, then Notifications > Display toast "Buteyko practice first".
   - Constraints: MacroDroid variable `practice_done` is False. Optionally also Date/Time > Time of day, for example 05:00 to 12:00, so the lock only applies in the morning.
5. In the Buteyko app, go to **Options > Advanced**, paste the link from step 2 into **Unlock link**, and press **Test the link**. `practice_done` should switch to True in MacroDroid.
6. Give MacroDroid the permissions it asks for (accessibility, to detect apps opening), and set its battery usage to **Unrestricted** in Android settings so it isn't put to sleep.

The link is called when a session dated today with at least one hold is saved. Sessions added by hand don't trigger it. If the phone is offline when saving, the app tries again when it's back online, the same day.
