# Server Management & Lifecycle

PocketMC provides end-to-end lifecycle management for local Minecraft servers. Each server runs in an isolated directory with its own configurations, world data, ports, and runtime environment.

---

## 📦 Supported Server Types

PocketMC supports 7 major server software types out of the box:

| Server Software | Edition | Ecosystem & Description |
|---|---|---|
| **Vanilla Java** | Java | Official Mojang server software. Pure unmodded experience. |
| **Paper** | Java | High-performance fork of Spigot with PaperMC v3 API support. Ideal for plugin ecosystems (Bukkit/Spigot/Paper). |
| **Fabric** | Java | Lightweight, modern modular modding toolchain. Excellent performance with optimization mods (Sodium, Lithium). |
| **Forge** | Java | Industry standard for heavy Java modpacks and complex modded ecosystems. |
| **NeoForge** | Java | Next-generation community fork of Forge with enhanced modern mod loader APIs. |
| **Bedrock Dedicated Server (BDS)** | Bedrock | Official server binary from Mojang for native Minecraft Bedrock Edition (Windows/Mobile/Console). |
| **PocketMine-MP** | Bedrock | Extensible PHP-based Bedrock server engine powered by an app-managed PHP 8.2 runtime. |

---

## ☕ Managed Java & PHP Runtimes

Minecraft versions require specific Java versions to run. Attempting to run a 1.21 server on Java 8 or a 1.12 server on Java 21 causes fatal crashes. PocketMC handles this automatically.

### Automatic Version Mapping

| Minecraft Java Version | Managed Adoptium Runtime |
|---|---|
| **1.0 – 1.16.4** | Java 8 (Adoptium Temurin LTS) |
| **1.16.5 – 1.17.1** | Java 11 (Adoptium Temurin LTS) |
| **1.18 – 1.20.4** | Java 17 (Adoptium Temurin LTS) |
| **1.20.5 – 1.21.1** | Java 21 (Adoptium Temurin LTS) |
| **1.21.2+** | Java 25 (Adoptium Temurin) |

### Runtime Engine Highlights

- **Background Provisioning**: Java 25 is provisioned automatically; older versions are fetched on-demand when an instance requires them.
- **Checksum Verification**: All runtime binaries are verified against SHA-256 signatures where upstream signatures exist.
- **Custom Overrides**: Advanced users can override the Java executable path per instance or globally.
- **PocketMine PHP**: An app-managed PHP 8.2 PM5 binary is provisioned exclusively for PocketMine instances.

---

## ⚡ Server Controls & Process Lifecycle

- **Graceful Shutdown**: When stopping a server, PocketMC attempts an RCON `stop` or `save-all` sync command first. If RCON is unavailable, it gracefully falls back to stdin console shutdown commands before terminating the process.
- **Crash Detection & Auto-Restart**: Monitors server exit codes and standard error streams. If a crash is detected, PocketMC captures a sanitized crash snapshot and can execute an exponential-backoff auto-restart.
- **Power Management Guard**: While any server is actively running, PocketMC interacts with the Windows API to prevent the host machine from automatically entering sleep mode, ensuring 24/7 uptime for your players.
- **Preflight Port Checking**: Checks whether the target TCP/UDP ports are free before launch. If blocked, PocketMC suggests dynamic port resolution.

---

## 🔄 Instance Version Updates & Safe Rollback

Upgrading Minecraft versions can corrupt worlds if done incorrectly. PocketMC features an automated update pipeline:

1. **Target Selection**: Select the new desired server version.
2. **Compatibility Analysis**: PocketMC checks if the new version requires a newer Java runtime and analyzes installed mods/plugins for compatibility issues.
3. **Pre-Update Snapshot**: Creates a full rollback point before making changes.
4. **Staged Replacement**: Downloads and stages new binaries and dependencies in temporary storage.
5. **Atomic Promotion & Rollback**: Replaces old server files. If any step fails, PocketMC safely rolls back to the pre-update snapshot.

---

## 📥 Importing & Exporting Instances

### Importing Existing Server Folders
Have an existing Minecraft server folder on your PC?
- Click **+ New Instance > Import Server Folder**.
- PocketMC automatically parses the directory, detects the server type (Vanilla, Paper, Fabric, Forge, BDS, etc.), maps the existing `server.properties` and world files, and assigns the correct Java runtime.

### Exporting Instances
- Export any complete server instance (including world, configuration, add-on inventories, and `eula.txt`) into a compressed portable archive (`.zip`).
- Share the exported archive with friends or move it across different computers running PocketMC.

---

## 🖥️ System Boot Startup & Auto-Start

- **Launch on Windows Startup**: PocketMC can be configured under **Settings > Windows Startup** to launch automatically when you turn on your PC.
- **Per-Instance Auto-Start**: Configure critical servers to launch immediately upon app startup.
- **Run in System Tray**: PocketMC can run minimized in the system tray, allowing servers to stay online without keeping the full application window open.
