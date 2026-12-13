# VillagerAI for Windows

**Version 1.0.1 · Saves, weather and villager expressions** · December 12, 2026

[**Download the latest Windows ZIP**](https://davidicyrus.github.io/villagerai-updates/VillagerAI-Windows.zip) · [Release notes](https://github.com/davidicyrus/villagerai-updates/releases/latest) · [SHA-256](./SHA256SUMS.txt) · [Update log](./CHANGELOG.md)

Start a village and watch its people choose their own goals, build homes, trade and vote on laws. Each villager makes decisions using a local AI model on your PC.

**What changed in 1.0.1** · Large villages save correctly when trees extend beyond the original map. Delete a village from **Load Village**, adjust a saved hairstyle and see what caused a villager’s mood. Villagers recognize cool days and seek shelter in extreme temperatures.

**Upgrading from 1.0?** If the Player says no update website is configured, install the full ZIP once to repair the launcher. If the game is still open after a failed save, use **Save file** before closing it.

## Installation

1. Back up your village and close VillagerAI.
2. Download **VillagerAI-Windows.zip**. Right-click the ZIP and select **Extract All**. Choose a fresh folder.
3. Inside the extracted folder, double-click **Install VillagerAI.cmd** and follow the setup instructions.
4. Launch **VillagerAI Player** from your desktop.

## Updates

At startup, the configured Player checks the [signed update feed](https://davidicyrus.github.io/villagerai-updates/manifest.json) on GitHub Pages. It asks before installing a newer compatible game. The Player verifies the publisher’s signature and checks the downloaded ZIP against its signed size and SHA-256.

The [signed release manifest](./manifest.json) for **VillagerAI 1.0.1** uses game build **1.11.1**. If you have 1.0, the Player may show this build number in the update prompt. Choose **Install update** to get the game files or **Play installed version** to wait until a later launch. Once you have build 1.11.1, the same update will no longer appear.

The automatic update changes only the game files. If your launcher reports that no update website is configured, download the [full Windows ZIP](https://davidicyrus.github.io/villagerai-updates/VillagerAI-v1.0.1-Windows.zip) and follow the installation steps above to repair the Player.

## Recommended System Specifications

| Component | Recommendation |
|---|---|
| Operating system | Windows 11 (64-bit) |
| GPU | NVIDIA RTX 4060 Ti 16GB or better |
| VRAM | 16 GB or more |
| RAM | 32 GB or more |
| Processor | AMD Ryzen 5 3600, Intel Core i5-10400, or better |
| Storage | At least 20 GB of available SSD space |
| Node.js | Version 20 or newer |
| Internet | Broadband connection for installation |

These are estimated recommended minimum specifications, not officially tested hardware requirements.

## Important Information

- VillagerAI runs its artificial intelligence locally through Ollama.
- The first launch requires an approximately 8 GB AI model download, which may take 10–60 minutes or longer, depending on your internet speed.
- A 32K AI context size is recommended for balanced intelligence and performance.
- Computers with less than 16 GB of VRAM may experience slower AI response times.
- No paid AI subscription is required.
- Configured releases support secure automatic updates.
- Always download the latest official release for the newest features, improvements and bug fixes.

## Official Links

**Website:** https://sites.google.com/srcs.org/villagerai/home

**GitHub Downloads:** https://github.com/davidicyrus/villagerai-updates

**VillagerAI — A world that lives on its own.**
