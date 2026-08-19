# Getting Started with PocketMC

This guide covers how to install PocketMC, perform initial setup, and launch your first Minecraft server.

---

## System Requirements

| Specification | Requirement |
|---|---|
| **Operating System** | Windows 10 (version 1809 / build 17763 or higher) or Windows 11 |
| **Architecture** | 64-bit (x64) |
| **System Memory (RAM)** | 4 GB minimum (8 GB or more strongly recommended for modded or heavy servers) |
| **Runtime** | [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (prompted automatically by installer if missing) |
| **Internet Access** | Required for initial runtime downloads, server JAR fetching, marketplace browsing, updates, and cloud sync |

> [!NOTE]
> **No Global Java or PHP Required:** You do not need to install Java or PHP on your Windows system manually. PocketMC downloads, verifies, and manages isolated runtimes on demand.

---

## Installation

1. Download the latest installer: [`PocketMC-win-Setup.exe`](https://github.com/PocketMC/pocket-mc-windows/releases/latest).
2. Run the installer. It installs on a per-user basis into your local app directory and requires no administrator privileges.
3. Updates are managed automatically through Velopack. PocketMC checks for updates on launch or upon user request.

---

## Initial Configuration

When you first launch PocketMC:

1. **Choose Your App Root Directory**:
   - Select a folder on your drive (e.g., `D:\PocketMC_Data` or `C:\Users\<You>\PocketMC`).
   - All server instances, app-managed Java/PHP runtimes, backups, crash logs, and settings reside inside this root folder.
   - You can migrate or transfer this directory at any time from App Settings.

2. **Customize Appearance (Optional)**:
   - PocketMC supports Windows 11 Mica, Acrylic, Wallpaper Blur, and Solid Dark/Light themes.
   - Choose your preferred accent color or upload a custom wallpaper under **Settings > Appearance**.

---

## Creating Your First Server

1. Click **+ New Instance** in the sidebar.
2. **Select Server Software**:
   - **Java Edition**: Vanilla, Paper (recommended for performance and plugins), Fabric (lightweight modding), Forge, or NeoForge.
   - **Bedrock Edition**: Bedrock Dedicated Server (BDS) or PocketMine-MP.
3. **Choose Minecraft Version**:
   - PocketMC automatically fetches available release and snapshot versions.
   - For Paper, build selection is integrated directly into the wizard.
4. **Configure World and Rules**:
   - Set world name, MOTD, seed, gamemode (Survival/Creative), difficulty, and player limit.
   - Optional: Import an existing world archive or folder directly.
5. **Accept the Minecraft EULA** and click **Create Instance**.

PocketMC will automatically:
- Download the exact server JAR or binary.
- Provision the appropriate Java version (Java 8, 11, 17, 21, or 25) in the background.
- Validate port availability.
- Initialize the server directory structure.

---

## Starting and Joining

1. Open your server instance card from the **Dashboard**.
2. Click **Start Server**.
3. **Connect from your Minecraft Client**:
   - Connecting from the same computer: Use `localhost` or `127.0.0.1`.
   - Connecting from another computer on your local network: Use your LAN IP address (e.g., `192.168.1.50:25565`), shown directly on the server card.
   - Sharing with friends over the internet: See **[Networking & Public Access](Networking-&-Public-Access)** to enable one-click Playit.gg tunnels.
