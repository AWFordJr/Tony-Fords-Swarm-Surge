# Installing Tony Ford's Swarm Surge on Android (APK)

I made this game. — **Anthony W. Ford, Jr. (Tony Ford)**

This guide is for the official Android APK published on the [GitHub Releases](https://github.com/AWFordJr/Tony-Fords-Swarm-Surge/releases) page. The game is not distributed through the Google Play Store. It has **no Internet permission** and **collects no personal information**.

The wording below is generic and follows common current Android steps. Exact labels can vary slightly by device maker and Android version.

## 1. Download the APK

1. Open the [Releases](https://github.com/AWFordJr/Tony-Fords-Swarm-Surge/releases) page in a browser on your phone (or download on a computer and copy the file over).
2. Find the release you want (for example, 1.5.4).
3. Download the APK file (named like `TonyFords-SwarmSurge-v1.5.4.apk`) and, if provided, `SHA256SUMS.txt`.

## 2. Allow installing from this source

Android blocks installations from sources other than the Play Store until you allow them for that app.

1. Open the APK from your browser's download list or from a Files / file manager app.
2. If Android asks you to allow that app to install unknown apps, open the prompt and turn on **Install unknown apps** (or **Allow from this source**) for the browser or file manager you are using.
3. Return to the install screen and continue.

You can turn that permission off again afterward in Settings → Apps → special app access → Install unknown apps.

## 3. Google Play Protect messages

Because this app is **not on the Google Play Store**, Android or Play Protect may show a warning such as **unsafe app**, **blocked by Play Protect**, or a similar message. Sideloaded apps (including apps that are not signed by Google Play) often receive this kind of warning even when they are the official file from the developer. The warning by itself does not mean the file is malware.

If you see that message and you downloaded the APK from this project's GitHub Releases page:

1. Look for **More details**, **More info**, or **See details** and read what it says.
2. If you choose to continue, look for **Install anyway**, **Install without scanning**, or a similar option.

Only proceed if you are confident the file came from this repository's Releases page. When in doubt, delete the download, download it again from Releases, and check the SHA-256 checksum (next section).

## 4. Verify the download (recommended)

Each release that includes `SHA256SUMS.txt` lists a SHA-256 hash for the APK.

- On a computer, you can compare the hash of your downloaded APK to the line in `SHA256SUMS.txt` (for example, with `sha256sum` or `Get-FileHash` in PowerShell).
- Some Android file manager or checksum apps can also show a file's SHA-256 value.

If the hash does not match, do not install the file. Download it again from the official Releases page.

## 5. Updating an existing install

- **If the new APK is signed with the same key as the app already on your phone**, you can usually install it over the existing copy and keep your progress.
- **If the signature is different** (for example, a store-signed or earlier certificate versus a later debug- or release-signed build), Android will refuse the update. You would need to uninstall the old app first, then install the new APK.

**Always back up your save before uninstalling.** Uninstalling usually deletes the app's local data.

1. In the game, open **Backup** and use **Make save code** and/or **Export save file**. Keep that code or file somewhere safe, outside the app (email it to yourself, copy it to a notes app, or move the exported file off the device).
2. Uninstall only after you have confirmed the backup.
3. Install the new APK, then open **Backup** and **Restore** / **Import** your save.

## 6. Privacy and network use

The Android app is built **without the Internet permission**. It is designed to work offline. It does not collect personal information. Optional anonymous stats in Settings are **off by default** and, in this version, are not uploaded over the network.

---

## Windows (portable EXE)

The Windows build may be **unsigned**. Windows SmartScreen or a "Windows protected your PC" message can appear on first run. That is common for independent programs that are not digitally signed.

1. Download the portable EXE from the GitHub Releases page and, if you wish, verify it against `SHA256SUMS.txt`.
2. If SmartScreen appears, choose **More info**, then **Run anyway**, if you are satisfied the file came from this project's Releases page.

## Linux (AppImage)

1. Download the `.AppImage` from the GitHub Releases page.
2. Make it executable, then run it:

```bash
chmod +x TonyFords-SwarmSurge-*-x86_64.AppImage
./TonyFords-SwarmSurge-*-x86_64.AppImage
```

A `.tar.gz` archive is also published for each desktop release if you prefer to extract and run it that way.
