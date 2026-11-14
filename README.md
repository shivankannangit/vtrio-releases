# Triview

A Mac app for previewing a web page on desktop, tablet and mobile at the same time, side by side, and
for comparing sites, for example production against staging.

**[⬇ Download the latest version](https://github.com/shivankannangit/triview-releases/releases/latest)**
· Requires macOS 14 (Sonoma) or later · Runs natively on Apple silicon and Intel Macs

## Features

- **Desktop, Tablet and Mobile at once,** in realistic device frames at real screen sizes.
- **Sets:** each set has its own address bar and shows its page on all three devices. Add, remove,
  recolour and drag sets to compare several sites or environments.
- **Sync Sets:** open a page in one set and every set opens the same path on its own site.
- **Sync Navigation and Sync Scrolling:** a set's views follow each other's links and scrolling.
- **Same Content:** tablet and mobile show exactly what desktop loaded, even on pages that change on
  every load.
- **Bookmarks** with Finder-style colour tags.
- **Zoom** presets with a navigator mini-map, and a Light, Dark or System appearance.
- **Optional iCloud Drive sync** of your bookmarks and settings between your Macs.

## Installing

1. Download the `.dmg` from the [latest release](https://github.com/shivankannangit/triview-releases/releases/latest).
2. Open it and drag **Triview** onto **Applications**.
3. Open Triview from Applications.

**The first time you open it,** macOS may say it can't verify Triview. That's because it isn't signed
with a paid Apple Developer certificate. Open **System Settings ▸ Privacy & Security**, scroll down and
click **Open Anyway** (or Control-click Triview in Applications and choose **Open**). You only need to do
this once.

On first launch Triview asks where to keep its data: **on this Mac** or in **iCloud Drive** (shared by
your Macs). Then type an address into a set and press Return.

## Updating

Choose **Triview ▸ Check for Updates…**. If there's a newer version, Triview offers to download it.
Quit Triview, open the new DMG and drag Triview onto Applications, then choose **Replace**. Your
bookmarks and settings are stored outside the app, so they're kept.

Versions are named by release date, e.g. `20261113`. A second release on the same day becomes
`20261113a`, and so on.

## Privacy

- **Your bookmarks and settings are stored on your Mac,** or in your own iCloud Drive if you choose.
- Triview only connects to the sites you open, plus GitHub when you check for updates. There's no
  analytics or tracking.

## Keyboard shortcuts

| Action | Shortcut |
|---|---|
| New set | ⌘N |
| Reload all | ⌘R |
| Stop loading | ⌘. |
| Back / Forward | ⌘[ / ⌘] |
| Zoom in / out / actual size | ⌘+ / ⌘− / ⌘0 |
| Show or hide the zoom navigator | ⇧⌘N |
| Manage bookmarks | ⌥⌘B |

## Uninstalling

Drag **Triview** from Applications to the Trash. To also remove its bookmarks and settings, run this in
Terminal:

```sh
rm -rf ~/Library/"Application Support/Triview"
defaults delete com.shivankannan.triview
```

If you used iCloud, also delete the **Triview** folder in iCloud Drive (only if your other Macs no longer
use Triview).

## Other apps

- **[Vmail](https://github.com/shivankannangit/vmail-releases):** several Google accounts' Gmail, Calendar and
  Drive in one window, switched in a click.
- **[Vivvy DAW](https://github.com/shivankannangit/vivvy-releases):** play and practise your music, with a
  visualizer, markers, loops and Arturia MiniLab 3 support.
