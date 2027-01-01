# ChannelLoop releases

Installers for [ChannelLoop](https://channelloop.tv), a desktop video player that turns folders of videos into channels that play like live TV.

There's no source code here. Each [release](https://github.com/liamo94/channelloop-releases/releases) holds the installers, and the app checks this repo for updates.

## Download

| Platform | Installer |
| --- | --- |
| macOS (Apple silicon) | [ChannelLoop-arm64.dmg](https://github.com/liamo94/channelloop-releases/releases/latest/download/ChannelLoop-arm64.dmg) |
| macOS (Intel) | [ChannelLoop-x64.dmg](https://github.com/liamo94/channelloop-releases/releases/latest/download/ChannelLoop-x64.dmg) |
| Windows | [ChannelLoop-Setup.exe](https://github.com/liamo94/channelloop-releases/releases/latest/download/ChannelLoop-Setup.exe) |

Once installed, the app updates itself.

## What's in a release

- `.dmg` and `Setup.exe`: the installers.
- `.zip`: the Mac app, which macOS auto-update installs.
- `latest-mac.yml`, `latest.yml` and `.blockmap` files: the update feed and file hashes the app reads. You don't need to download them.

The "Source code" archives GitHub adds to every release are empty.

## Checking the Mac app

The Mac app is signed with a Developer ID and notarized by Apple. To check your copy:

```sh
spctl -a -vv /Applications/ChannelLoop.app
```

It should print `source=Notarized Developer ID` and `origin=Developer ID Application: Liam O'Donnell (M2Q9XTMK9B)`.

## Help

Email [support@channelloop.tv](mailto:support@channelloop.tv).
