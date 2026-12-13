<h1 align="center">Esa Snap - Keyboard-Driven Screenshot Utility for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-6366f1?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><i>Esa Snap - screen capture tool, region screenshot, clipboard save, keyboard shortcut</i></p>

<p align="center"><img src="./assets/cover.png" alt="Esa Snap on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Launch the Installer</h2>

<p align="center">
  <a href="https://eminesetiawan.github.io/esa-snap/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Esa Snap

Esa Snap is a Windows desktop utility from Esa Software that captures screen regions and saves them to a file or clipboard using a single keyboard shortcut. It skips full-screen editors and annotation panels, focusing on fast region grabs for people who take many screenshots per day.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 | Windows 11 22H2 or later |
| CPU | 1 GHz dual-core | 2 GHz quad-core |
| RAM | 2 GB | 4 GB or more |
| GPU | Any DirectX 9 capable adapter | Integrated graphics with WDDM 2.0 |
| Storage | 40 MB free space | 200 MB free space for saved captures |
| Capture target | Single monitor, 1080p | Multi-monitor setup, up to 4K per display |

## Recipes

### Recipe 1: Capture a region and copy it to the clipboard

Grab an area of the screen without touching the file system.

1. Press the capture hotkey (default `Ctrl+Shift+S`) to arm Esa Snap.
2. Drag a rectangle over the region you want on screen.
3. Release the mouse button; the selection is copied to the clipboard.
4. Paste into any app with `Ctrl+V`.

**Gotcha:** If the clipboard already holds a large image, the new capture replaces it silently, so paste before capturing again.

### Recipe 2: Save a region directly to a PNG file

Write the capture straight to disk without a clipboard round trip.

1. Open Esa Snap settings from the tray icon.
2. Set the default output destination to Folder and choose a path.
3. Set the file format to PNG and pick a naming pattern.
4. Press the capture hotkey, drag the region, and release.
5. Confirm the file appears in the target folder.

**Gotcha:** A stale or deleted output folder makes captures fail; Esa Snap does not recreate missing directories automatically.
​
### Recipe 3: Rebind the capture shortcut to avoid a conflict
​
Change the hotkey when another app already owns the default combination.

1. Right-click the Esa Snap tray icon and choose Settings.
2. Open the Shortcuts tab.
3. Click the current hotkey field and press the new combination.
4. Click Apply, then test the shortcut while another app is focused.

**Gotcha:** Some keys are reserved by Windows or by games in fullscreen mode; if the new combo does nothing, try a combination with `Ctrl+Alt`.

### Recipe 4: Capture a region from a second monitor

Take a screenshot from a display that is not the primary one.

1. Make sure the capture mode is set to All monitors in Settings.
2. Press the capture hotkey while the cursor is on the target display.
3. Drag the region across the second screen.
4. Release to save or copy per your output setting.

**Gotcha:** Mixed DPI scaling between monitors can shift the captured region by a few pixels; set both displays to the same scale factor if accuracy matters.

### Recipe 5: Save dated filenames for a bug report

Produce consistently named screenshots you can attach to a ticket.

1. In Settings, set the filename pattern to include the date token, for example `snap-{date}-{time}`.
2. Choose the output folder shared with your report workflow.
3. Capture each relevant screen with the hotkey in sequence.
4. Attach the resulting files to the ticket in filename order.

**Gotcha:** The time token uses the system clock, so screenshots taken within the same second can collide and overwrite; add a counter token if you capture rapidly.

### Recipe 6: Capture without leaving the current window focused

Grab UI details from an app you cannot or do not want to click away from.

1. Switch capture mode to Delayed in Settings and set a short delay such as 3 seconds.
2. Press the capture hotkey, then open the menu or hover state you need.
3. Wait for the delay to expire while the region selector appears.
4. Drag the region and release.

**Gotcha:** Hover-only tooltips vanish once the cursor moves to drag the selection, so include them by capturing a slightly larger region first.

## FAQ

### Can Esa Snap capture a region while a game runs in exclusive fullscreen?
​
Usually not, because exclusive fullscreen bypasses the normal desktop composition path. Run the game in borderless windowed mode if you need captures.

### Where does Esa Snap store my capture history?

Saved files go to the output folder you configure, and no separate history database is kept unless the History option is enabled in Settings. Check that folder first when a capture seems missing.

### Does Esa Snap upload screenshots anywhere?

No. Captures stay local and go only to the clipboard or the folder you choose, with no background upload step.

### Can I change the image format after a capture?

The format is applied at save time, so set PNG, JPEG, or BMP before capturing. To convert an existing file, re-save it from an image editor.

## Notes

Esa Snap is a product of Esa Software. Windows is a trademark of Microsoft Corporation. Screen capture behavior can differ across display drivers, DPI configurations, and application rendering modes, so verify results in your own environment.

<!-- m:8e93b229af -->

