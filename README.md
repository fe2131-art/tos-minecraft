# minecraft for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for minecraft 26.4.1,
packaged unmodified from the official upstream Docker image.
Official site: https://www.minecraft.net/en-us/download/server
Help / documentation: https://github.com/itzg/docker-minecraft-server
Source repository: https://github.com/fe2131-art/tos-minecraft
Publisher: fe2131-art

## Package contents

The submitted package (`minecraft-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `minecraft-fe2131art.lang`, `minecraft-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-minecraft#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-minecraft (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no version or update check. On first start it downloads the Mojang server jar (26.4.1) from Mojang (piston-data.mojang.com); the jar is Mojang proprietary software under the Minecraft EULA and is never redistributed by us. Players join with a Minecraft: Java Edition account (online-mode authentication against Mojang session servers). RCON is off. No web UI — join with a Java Edition client at <NAS>:19641 (TCP 25565). It runs as a non-root user (1000:1000) with the stock entrypoint. Whitelist is off by default; enable it before exposing the port. The TOS Open link is plain HTTP because this app has no web UI — the port serves the Minecraft protocol over TCP, not a website; keep the port on a trusted LAN only. This package is not affiliated with or endorsed by Mojang or Microsoft.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no version or update check. On first start it downloads the Mojang server jar (26.4.1) from Mojang (piston-data.mojang.com); the jar is Mojang proprietary software under the Minecraft EULA and is never redistributed by us. Players join with a Minecraft: Java Edition account (online-mode authentication against Mojang session servers). RCON is off. No web UI — join with a Java Edition client at <NAS>:19641 (TCP 25565). It runs as a non-root user (1000:1000) with the stock entrypoint. Whitelist is off by default; enable it before exposing the port. The TOS Open link is plain HTTP because this app has no web UI — the port serves the Minecraft protocol over TCP, not a website; keep the port on a trusted LAN only. This package is not affiliated with or endorsed by Mojang or Microsoft.
