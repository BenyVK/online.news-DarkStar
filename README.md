# online.news-DarkStar

Live configuration for the **DarkStar SAMP Launcher** (Android).

The launcher downloads **this README** every time it starts and reads the JSON block below.
Edit the block, commit, and every player's launcher picks up the change: no new APK needed.

What you can change from here:

| You want to…                                   | Edit this                         |
|------------------------------------------------|-----------------------------------|
| Tell players a new launcher version is out     | `launcher.versionCode` + `apkUrl` |
| Ship new or changed game files                 | `gameFiles.version` + `url`       |
| Move the game files download to another host   | `gameFiles.url` / `mirrorUrl`     |
| Post news on the home screen                   | `news`                            |
| Change a server's IP/port, add or remove one   | `servers`                         |
| Show a short message at the top of the home    | `announcement`                    |
| Set Donate / Telegram / Discord / Website links | `links`                           |

> ⚠️ **Keep the two `DARKSTAR-CONFIG` marker lines and keep the JSON valid.**
> If the JSON is broken, the launcher ignores it and keeps using the last good copy it saved.
> Check it at <https://jsonlint.com> before you commit if you are unsure.

---

## Live config

<!-- DARKSTAR-CONFIG:START -->
```json
{
  "launcher": {
    "versionCode": 2,
    "versionName": "1.2",
    "apkUrl": "https://github.com/BenyVK/online.news-DarkStar/releases/latest/download/DarkStar.apk",
    "changelog": "Live news and servers from GitHub, real ping and player count, in-app game file downloads.",
    "mandatory": false,
    "gamePackage": ""
  },
  "gameFiles": {
    "version": 1,
    "url": "https://github.com/BenyVK/online.news-DarkStar/releases/download/files-v1/cache.zip",
    "mirrorUrl": "",
    "sizeMb": 54,
    "changelog": "First release of the game files."
  },
  "announcement": "",
  "news": [
    { "title": "Night City update is live", "date": "24 OCT 2026", "image": "res:news_city", "link": "" },
    { "title": "Drift season opens tonight", "date": "18 OCT 2026", "image": "res:news_meet", "link": "" },
    { "title": "Winter map arrives soon", "date": "10 OCT 2026", "image": "res:news_winter", "link": "" }
  ],
  "servers": [
    {
      "name": "DarkStar RP",
      "subtitle": "Roleplay · Server",
      "host": "176.32.39.214",
      "port": 7777,
      "icon": "star",
      "maxPlayers": 100,
      "available": true,
      "events": ["2x Bonus", "Free Cars"]
    },
    {
      "name": "Drift City",
      "subtitle": "Drift · Server",
      "host": "",
      "port": 7777,
      "icon": "bolt",
      "maxPlayers": 0,
      "available": false,
      "events": []
    }
  ],
  "links": {
    "donate": "",
    "telegram": "",
    "discord": "",
    "website": "https://github.com/BenyVK/online.news-DarkStar"
  }
}
```
<!-- DARKSTAR-CONFIG:END -->

---

## Field reference

### `launcher`: the launcher app itself

| Field         | Type    | Meaning |
|---------------|---------|---------|
| `versionCode` | number  | Version number of the **newest** launcher. If it is higher than the `versionCode` of the installed app, players see an update popup and a banner. Must match `versionCode` in `DarkStar/app/build.gradle` of the APK you publish. |
| `versionName` | text    | Version shown to players, e.g. `"1.2"`. |
| `apkUrl`      | link    | Where the new APK can be downloaded. Opened in the browser when the player taps **Update**. |
| `changelog`   | text    | What changed. Shown in the update popup. Use `\n` for a new line. |
| `mandatory`   | true/false | `true` = players cannot close the popup: only **Update** or **Exit**. Use it for breaking changes only. |
| `gamePackage` | text    | Optional. Android package name of the SAMP game client. If it is set and installed, **Connect** starts it after writing the nickname and server into the game files. Leave `""` if you don't use a separate client. |

### `gameFiles`: the game data (the `cache` folder)

| Field       | Type   | Meaning |
|-------------|--------|---------|
| `version`   | number | Version of the game files. Raise it by 1 every time you upload new files: players who have an older version get an **Update** button. |
| `url`       | link   | Direct download link to the `.zip`. |
| `mirrorUrl` | link   | Optional second link. Used automatically if `url` fails (good for players where GitHub is slow or blocked). |
| `sizeMb`    | number | Shown to the player before downloading. |
| `changelog` | text   | Shown in the download popup. |

Files are unpacked to `Android/data/ir.gharri.darkstar/files/` on the phone.
The zip can contain the **contents** of the `cache` folder (`SAMP/`, `anim/`, `audio/`, …) or the `cache` folder itself; both work.

### `news`: cards on the home screen

| Field   | Meaning |
|---------|---------|
| `title` | Headline. |
| `date`  | Any text, e.g. `"09 DEC 2026"`. |
| `image` | A picture link (`https://…jpg/png`), **or** `res:news_city`, `res:news_meet`, `res:news_winter` for the pictures built into the app. About 16:9, under 500 KB. |
| `link`  | Optional. Opened when the card is tapped. |

The first item is shown first. Tip: upload images into an `images/` folder in this repo and use
`https://raw.githubusercontent.com/BenyVK/online.news-DarkStar/main/images/<file>.jpg`.

### `servers`: the server cards

| Field        | Meaning |
|--------------|---------|
| `name`, `subtitle` | Text on the card. |
| `host`, `port`     | Server IP (or domain) and port. The launcher pings it for **live player count and ping**, and writes it into `SAMP/settings.ini` when the player connects. |
| `icon`       | `star`, `bolt`, `people`, `person` or `wallet`. |
| `maxPlayers` | Shown until the live query answers. |
| `available`  | `false` shows the card as **Coming soon** (also when `host` is empty). |
| `events`     | Up to 4 short tags shown on the connect panel, e.g. `["2x Bonus"]`. Use `[]` for none. |

### `announcement`

One short message shown at the top of the home screen. `""` hides it.

### `links`

`donate`, `telegram`, `discord`, `website`: buttons on the Donate page. `""` hides a button.
When `donate` is set, the Donate page switches from "Coming soon" to an open Donate button.

---

## How-to

### Release a new launcher version

1. In `DarkStar/app/build.gradle` raise `versionCode` (e.g. `2` → `3`) and set `versionName` (e.g. `'1.2'`).
2. Build the APK and upload it to a new **GitHub Release** of this repo as an asset named exactly **`DarkStar.apk`**.
   Because `apkUrl` points at `releases/latest/download/DarkStar.apk`, it always serves the newest release: you don't need to change the link.
3. In the block above set `"versionCode": 3`, `"versionName": "1.2"` and write the `changelog`. Commit.

### Update the game files

1. Zip the updated `cache` folder (or its contents).
2. Create a Release (e.g. tag `files-v2`) and upload the zip as `cache.zip`.
3. Set `"version": 2` and `"url": "https://github.com/BenyVK/online.news-DarkStar/releases/download/files-v2/cache.zip"`. Commit.

### Change where files are downloaded from

Only edit `gameFiles.url` (and optionally `mirrorUrl`) or `launcher.apkUrl`. Any direct link works
(GitHub Releases, your own website, a CDN). It must start the download directly, not open a web page.
If the files themselves did not change, you don't need to raise `version`.

### Change a server's IP

Edit `host` / `port` in `servers`. Players get it on their next launcher start.

---

## Notes

- **How fast changes arrive:** GitHub caches this file for up to ~5 minutes. The launcher also tries
  `cdn.jsdelivr.net` as a backup source, which can take up to ~12 hours to refresh. Players can
  force a check in **Settings → Check for updates**.
- **Offline:** the launcher saves the last config it downloaded and uses it when there is no internet.
  On the very first start without internet it uses the defaults built into the APK.
- **Don't rename this repo or the `main` branch**: the launcher looks for exactly
  `BenyVK/online.news-DarkStar` → `main` → `README.md`. (The address is in
  `app/src/main/java/ir/gharri/darkstar/remote/ConfigRepository.java` if you ever need to move it.)
- Everything outside the two marker lines is free text; edit it as you like.
