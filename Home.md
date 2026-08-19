# PocketMC Windows Wiki

Welcome to the official documentation for PocketMC Windows, the native, local-first Minecraft server management application for Windows 10 and 11.

PocketMC removes the complexity of running local Minecraft servers. It handles software downloads, isolated server instances, managed Java and PHP runtimes, startup and shutdown lifecycles, live metrics, persistent logs, player management, automated backups, cloud replication, Playit.gg tunnels, and remote web access through a modern, responsive Windows UI.

---

## Wiki Navigation

| Section | Description |
|---|---|
| **[Getting Started](Getting-Started)** | System requirements, installation, initial configuration, and creating your first server. |
| **[Server Management](Server-Management)** | Managing Vanilla, Paper, Fabric, Forge, NeoForge, Bedrock (BDS), and PocketMine-MP instances. |
| **[Managed Runtimes](Server-Management#managed-java-and-php-runtimes)** | App-local Adoptium Java (8-25) and PHP runtimes with automatic version detection. |
| **[Networking & Public Access](Networking-&-Public-Access)** | Playit.gg tunneling, Interactive Ports Map, Simple Voice Chat UDP setup, and UWP loopback fixes. |
| **[Bedrock & Java Cross-Play](Bedrock-Java-Cross-Play)** | Automated Geyser and Floodgate setup for cross-platform multiplayer. |
| **[Mods, Plugins & Add-ons](Mods-Plugins-&-Addons)** | Modrinth, CurseForge, .mrpack modpack imports, Bedrock add-on support, and auto-updates. |
| **[Backups & Cloud Replication](Backups-&-Cloud-Replication)** | Locked-file tolerant backups, scheduled retention, safe restore pipeline, and Google Drive / Dropbox / OneDrive sync. |
| **[Remote Control & Web Dashboard](Remote-Control-&-Web-Dashboard)** | Browser dashboard, QR code pairing, Playit/Cloudflare HTTPS tunnels, and Discord DM notifications. |
| **[AI Analytics & Diagnostics](AI-Analytics-&-Diagnostics)** | Structured log summaries with Gemini, OpenAI, Claude, Mistral, Groq, or Ollama. |
| **[Architecture & Development](Architecture-&-Development)** | Clean Architecture overview, test suite guidelines, and building from source. |
| **[Troubleshooting & FAQ](Troubleshooting-&-FAQ)** | Solutions for port conflicts, Bedrock connectivity, and crash recovery. |
| **[Roadmap](Roadmap)** | Project status, completed milestones, and upcoming features. |

---

## Core Philosophy

- **Local-First and Machine-Owned**: Your worlds, configs, and server files live on your computer in the folder of your choice. PocketMC does not lock you into proprietary formats.
- **Zero Global Runtime Conflicts**: PocketMC provisions and isolates Java 8, 11, 17, 21, 25, and PHP 8.2 in its own directory without modifying your system's global PATH or environment variables.
- **Reliable Engineering**: Built on Clean Architecture with atomic file writes, pre-update snapshots, rollback protection, locked-file-tolerant backup streams, and a 100% automated test suite pass rate.
- **Easy Sharing**: Public access without port forwarding via Playit.gg and Cloudflare tunnels, cross-play via Geyser/Floodgate, and Discord notifications for remote server links.

---

## Community & Links

- **GitHub Repository**: [PocketMC/pocket-mc-windows](https://github.com/PocketMC/pocket-mc-windows)
- **Discord Server**: [Join our Discord](https://discord.gg/wJHJy64sR4)
- **Reddit**: [r/PocketMC](https://www.reddit.com/r/PocketMC/)
- **YouTube**: [@OfficialPocketMC](https://www.youtube.com/@OfficialPocketMC)
- **Support the Project**: [Buy Me A Coffee](https://buymeacoffee.com/sahaj33)