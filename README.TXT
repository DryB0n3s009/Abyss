ABYSS LAUNCHER
Pre-Alpha 1.01 | December 14, 2026 | Tested on AYN Thor

AT A GLANCE
===========

Abyss is a minimalist launcher for the Thor's bottom screen. Keep your
game or frontend on top while you open apps and shortcuts below.

- Swipe up from the bottom center to open the app drawer. Search by name
  or tap and drag on the letter index. Tap an app to open it below.
- Hold an app in the drawer or an assigned shortcut to choose the top or
  bottom screen for that launch.
- Hold the center of the home screen for Appearance. Pick a wallpaper,
  reset to black, choose 4, 2, or 0 shortcuts, switch icon color, and turn
  the date and time or battery percentage on or off.
- With the clock or battery visible, tap the center three times quickly.
  Drag the display, adjust Size, and tap Done.
- With Abyss Home enabled, tap the physical house button once for Abyss
  below, twice for ES-DE above and Abyss below, or hold it for Recents.
- Turn off the Abyss Home Quick Settings tile to restore stock Home
  behavior. The separate AYN button opens the Thor performance drawer.

1. INSTALLATION AND FIRST USE
=============================

Install Abyss-Pre-Alpha-1.01.apk on the Thor. If you already use this
project's debug build, install it as an update to keep your settings.

With USB debugging enabled, an example from a terminal in this folder is:

    adb install -r Abyss-Pre-Alpha-1.01.apk

To enable physical House-button routing:

1. Open Android Settings > Accessibility > installed services and enable
   Abyss Home Logger.
2. Swipe down twice, open Quick Settings Edit (the pencil), and add the
   Abyss Home tile. Tap it to turn routing on. It starts off on a fresh
   install.
3. Once routing is on, press the house button once to open Abyss below.
   ES-DE can remain the default Home app on the Thor. The double-press
   action targets the installed ES-DE frontend.

2. APP DRAWER AND DISPLAY SELECTION
===================================

Start a swipe in the bottom-center area of Abyss, just above Android's
navigation bar. The drawer shows installed apps with launcher entries
in alphabetical order. The drawer and shortcut picker share the home
wallpaper. Both use black if no wallpaper is selected.

Search apps filters by name as you type. The right-hand letter index
tracks the filtered list. Tap a letter or drag along the index to jump.
The index hides when fewer than two letter groups are available. Close
apps or Android Back returns to the home screen. Closing the drawer
clears the search.

A normal tap launches an app on the bottom screen. Hold an app to choose
Open on top screen or Open on bottom screen. This choice is for one
launch. Later taps still use the bottom screen. Android and individual
apps can limit secondary-display behavior.

3. HOME SHORTCUTS
=================

Tap a plus sign in an empty corner and choose an app. Tap its icon to
open the app below. Hold an assigned icon for the screen choices or
Edit shortcut. In Edit shortcut, select a replacement or tap Clear
shortcut to empty that slot.

Hold the center of the home screen, then open Appearance > Edit apps:

- Grayscale icons starts on. Turn it off for the original app colors.
- 4 apps shows all four corner slots. This is the default.
- 2 apps shows the top-left and top-right slots and clears the two
  bottom assignments. Returning to 4 apps shows empty bottom slots.
- 0 apps hides the corner slots and keeps the assignments saved at the
  time you select it. The swipe-up drawer is still available.

4. WALLPAPER, DATE, TIME, AND BATTERY
====================================

Hold the center of the home screen to open Appearance.

- Choose image opens the system image picker. Abyss remembers the selected
  image and dims it slightly so text and icons stay readable. If the
  original image becomes unavailable, choose it again or choose another.
- Reset to black removes the selected wallpaper from Abyss.
- Date and time shows the weekday, calendar date, and local time.
- Battery percentage can be enabled independently. With both settings
  on, it appears beside the clock.

Date and time and Battery percentage both start off. To move or resize
the display when either one is on, tap the home-screen center three
times quickly. Drag the display, use the Size slider, then tap Done.
Abyss saves the size and position across restarts.

5. HOUSE BUTTON, RECENTS, AND RECOVERY
=====================================

With Abyss Home Logger enabled and the Abyss Home tile on:

- Single press opens Abyss on the bottom. The current top app stays open.
- Double press within 300 ms opens ES-DE above and Abyss below.
- Long press uses Android's hold duration to open the standard Recent
  apps screen. Releasing the button completes the gesture.

The AYN performance button is separate from the house button. Abyss
handles the Thor's physical house key. The AYN button continues to open
the performance drawer.

To restore stock Home behavior, turn the Abyss Home tile off. On the
tested Thor setup, Home then acts on the last-touched screen. If the tile
is unavailable, disable Abyss Home Logger under Android Accessibility.
Abyss is excluded from Recents, so it stays out of the list cleared by
Clear All.

6. BUILD AND RESTORE
====================

Pre-Alpha 1.01 adds the white calligraphic A launcher icon on a black
background. The APK is the tested debug build with package ID
com.example.abyss. Android reports versionName 1.0 and versionCode 1.
Pre-Alpha 1.01 is the archive label.

For the exact tested binary, use the included APK. To edit or rebuild
this snapshot, extract Abyss-Pre-Alpha-1.01-source.zip to a separate
directory, open its Abyss folder in Android Studio, sync Gradle, and
generate a debug APK. The source backup includes the Gradle wrapper and
project configuration. Local SDK paths, caches, build output, and
signing keys are machine-specific and are omitted. The contents of a
rebuild can vary with the toolchain or debug signing key.
