# Publishing a Windows build

Keep the Google Sites button on [VillagerAI-Windows.zip](https://davidicyrus.github.io/villagerai-updates/VillagerAI-Windows.zip). Use [Latest release](https://github.com/davidicyrus/villagerai-updates/releases/latest) for the notes.

Public version **1.0.4** uses build **1.11.4**. Use public versions for tags, download labels, release titles and player-facing text. Keep the signed build number increasing independently for the updater. Sign the exact versioned archive on the original PC. Verify that the live download matches the signature before publishing the manifest.

1. Test the build and scan for personal data, keys and local saves. Keep signing tools and private keys on the publisher’s PC.
2. Add the versioned Windows ZIP at the repository root and copy the same file to `VillagerAI-Windows.zip`. Keep old versioned files unchanged. Update SHA256SUMS.txt, README.md and CHANGELOG.md. Publish those files together on main.
3. Wait for Pages. Download both ZIPs over HTTPS and confirm the SHA-256 matches the tested build. Create a GitHub Release with the versioned Pages link at the top. Mark the release as latest.
4. On the original signing PC, verify the release version, the direct **versioned** Pages URL, minimum compatible Player version, byte count, SHA-256 and release notes. Sign that payload with the original offline RSA key. Verify the result with the public key pinned in the distributed Player. Never point a signed manifest to the changing download alias.
5. Publish only the signed envelope as `manifest.json` at the root after the versioned ZIP is live. Never upload private keys. Keep the trusted Player configuration in place.
6. Fetch the live manifest and confirm an older compatible Player offers the update. Verify the current version reports no update, test installation and rollback on Windows and check a saved village.

The web download and the Player feed are independent. A GitHub Release alone cannot authorize the Player to install anything. A compatible Player checks the feed at launch and asks the player before updating the game.
