![Twitch on PS Vita](https://press-start.com.au/wp-content/uploads/2016/07/Twitch-VITA.jpg)

# PS Vita Twitch Plugin

Experimental taiHEN plugin for the original PS Vita Twitch app.

| App | Supported title ID | Plugin folder |
| --- | --- | --- |
| Twitch (US) | `PCSE00788` | [`twitch/`](twitch/) |

## Requirements

- A homebrew-enabled PS Vita running taiHEN (HENkaku / Ensō).
- The original supported US Twitch app (`PCSE00788`) installed.
- Wi-Fi access.
- Testing used a system with `itls.skprx` installed; operation without it has not been verified.

## Installation

1. Copy both files to the following locations using VitaShell:

   | File | Destination |
   | --- | --- |
   | `twitch/vita-twitch-compat.suprx` | `ur0:tai/vita-twitch-compat.suprx` |
   | `twitch/vita-twitch-service.suprx` | `ux0:data/vita-twitch-service.suprx` |

2. Add the entries from [`config-snippet.txt`](config-snippet.txt) to your active taiHEN configuration (`ur0:tai/config.txt` or `ux0:tai/config.txt`):

   ```text
   *PCSE00788
   ur0:tai/vita-twitch-compat.suprx
   ```

   If the `*PCSE00788` section already exists, add the plugin line to that section.

3. Reboot the Vita, then open Twitch. It may take up to a minute to finish loading.

The compatibility plugin loads `vita-twitch-service.suprx` automatically from
`ux0:data/`. Only the compatibility plugin needs an entry in the taiHEN config.

## Features and limitations

- Browse live previews, games, and channels; search and play live streams up to 480p.
- Playback of past Twitch broadcasts has not been verified in the app.
- Twitch does not require a PSN account or a separate computer for operation.
- Account login, following, chat, and subscriptions are unavailable.
- Twitch lists are limited to the first 30 results. Streams may begin with an ad break.
- Support is limited to the US `PCSE00788` version. Other app versions may not work.

## Troubleshooting

- **Twitch shows a PSN sign-in screen:** confirm that the installed app is the supported US `PCSE00788` version.
- **An error mentions `lootKit.init`:** close the app and launch it again.
- **Twitch cannot connect:** check Wi-Fi and confirm that `vita-twitch-service.suprx` is in `ux0:data/`. If an old `ux0:data/vita-twitch/base.txt` override exists, remove it.
- **Video is black or frozen:** leave the video and open it again.

## Uninstall

Remove the Twitch plugin entry from the active taiHEN configuration, delete
`ur0:tai/vita-twitch-compat.suprx` and `ux0:data/vita-twitch-service.suprx`, and reboot.

## Checksums

[`SHA256SUMS`](SHA256SUMS) contains SHA-256 checksums for both plugin files. From the repository folder:

```sh
shasum -a 256 -c SHA256SUMS
```

## Support

❤️ If you'd like to support my work, [donate on Ko-fi](https://ko-fi.com/toastedfrog).
