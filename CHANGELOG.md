# Changelog

Nooko Launcher shows the section for its own version in **Nooko Launcher settings → Updates** after an update.
After an update, a card on the home screen shows the first 6 entries. Put the 6 most interesting changes first. Put small fixes last, as plain lines.
The build stops if `versionName` has no section here.

Write every entry in ASD-STE100 Simplified Technical English:

- Write one idea in each sentence. Use 20 words or fewer in each sentence.
- Use the active voice and the present tense.
- Write instructions as commands: "Select **Updates**", not "**Updates** can be selected".
- Use one word for one thing. Use the names that Nooko Launcher shows on the screen.
- Start each entry with "- ". Nooko Launcher shows each entry as one item. It removes `**` marks.

Put changes that are not released under `## Unreleased`. Rename that heading to the version number when you release.

## 1.2.7

- **Only what's streaming.** A new switch, under TMDB artwork, hides films only in theaters and shows what's popular on your streaming services instead.

## 1.2.6

- **TMDB categories.** Select Films, Series or both for the TMDB row, under TMDB artwork.
- **The full-screen picture shows at once.** Its details (genres, cast, services) are cached too now, so a cached title no longer waits on TMDB before it shows.
- **A second focus leak fixed.** The full-screen picture could still steal focus back after you opened an app, if its details arrived just after you left. Fixed.
- **Clearer name.** The Android TV row is now called Continue Watching.

## 1.2.5

- **The TMDB picture loads again after a restart.** An empty answer from TMDB no longer overwrites the saved cards, so the cold-start picture shows again.
- **Opening an app stays smooth.** The TMDB row no longer rebuilds itself after you have already left Home, so it can't pull focus back from the app you opened.

## 1.2.4

- **The TMDB picture shows at once.** With it on, Nooko Launcher now keeps last session's cards. It shows them right away on start, before it asks TMDB for new ones.

## 1.2.3

- **All apps shows banners.** With banner icons on, the All apps grid shows the same banners as the home row, not icons and names.
- **Clearer top icons.** A selected icon in the top row now sits on a plain dark circle, so it stays readable over any picture.

## 1.2.2

- **Top icons match the full-screen picture.** With the fullscreen TMDB picture on, the top icons' glass now shows that picture, not the wallpaper behind it.

## 1.2.1

- **The Appstore opens on Fire TV.** Fire OS shows the Appstore inside Amazon's home screen. Nooko Launcher no longer sends you back from it. Press Home to come back. Turn off other apps that redirect Home first.

## 1.2.0

- **New Home setup.** On first start, and from **Run setup again** in settings, Nooko Launcher shows every way to make Home open it. The best way for your TV is first.
- **Three steps on the TV.** Select **On this TV**. Turn on Developer options, then USB debugging, then select **Connect**. Each step ticks itself when you come back with Back.
- **Other ways.** You can also set it from a computer with one adb command, or by hand in Accessibility.

## 1.1.0

- **New support link.** The heart button and the support page now open ko-fi.com/zenmode. The QR code does not change.

## 1.0.9

- **More variety in the TMDB cards.** Nooko Launcher now picks the cards from 100 trending titles, not 40. The row changes more each time it refreshes.

## 1.0.8

- **Set up without a computer.** The Home button, the TMDB screensaver and the screensaver timer need one permission that only adb can give. Select **Allow it now**. Nooko Launcher gives it to itself. Turn on ADB debugging first, then answer one question on the TV.
- **The Home button switches on by itself.** After the permission is given, Nooko Launcher turns on its Home accessibility service for you.

## 1.0.7

- **Wallhaven wallpapers.** Reddit no longer answers apps, so the Reddit wallpaper is now Wallhaven. It shows one random picture a day from the topics you turn on, such as Nature, Space or Abstract. Your Reddit choice moves to Wallhaven by itself.
- **A shorter list of streaming services.** **My streaming services** shows the main services and the five biggest in your country. Select **More services** to see them all. The ones you picked stay on.

## 1.0.6

- **Every screen speaks your language.** Italian, French, Spanish, Portuguese, Turkish and Arabic now have all the menus, labels, hints and pop-ups. The pages that open on your phone for the TMDB key and photo upload follow the TV language too.
- **The heart messages are translated.** Each language has its own ten messages.
- **Subreddit list.** Each subreddit shows its name, a line about it, and a switch on the right.
- **Reddit wallpaper.** r/TVWallpapersSFW is added to the subreddits, and it is the one on by default. The wallpaper is one random picture a day. Reddit problems are now written to the log.
- **Clearer help text.** The screensaver help no longer mentions features that are gone.

## 1.0.5

- **White clock and icons over the TMDB picture.** In fullscreen, the clock, the date and the top icons are always white. The wallpaper behind the picture no longer changes them.
- **Smaller detail lines.** The year, rating, director and cast lines use a smaller font.
- **Load your ATV Launcher settings.** Install ATV Launcher 1.7.4 or newer. In Nooko Launcher, select **Backup**, then **Load settings**. Nooko Launcher asks ATV Launcher for your settings, so no file is needed.

## 1.0.4

- **Updates are found again.** The update check, the weather and the place search no longer use saved answers. Nooko Launcher always asks the web.

## 1.0.3

- **Load settings finds the ATV Launcher backup.** Nooko Launcher asks to read files on Android 8 to 12, then looks in the places ATV Launcher saved its backup.
- **Watch Next is hidden for now.** The Watch Next switch and its sign-in settings are removed from **TMDB trending**. The cards always show TMDB trending titles.

## 1.0.2

- **More to read on the heart card.** Ten messages now, and a new one shows each time you open the card.

## 1.0.1

- **Support Nooko.** Select the heart in the top bar. A card shows a large QR code for Ko-fi. Scan it with your phone.

## 1.0.0

- **Welcome to Nooko Launcher.** A calm home screen for Android TV and Google TV, with your apps on a glass shelf.
- **Film and series cards.** Trending titles show as cards or fullscreen, with the streaming services you picked.
- **Wallpapers.** Use your own photos, the Bing picture of the day, or pictures from Reddit by theme.
- **Backup.** **Save settings** keeps every setting you can change in one file.
