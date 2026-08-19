# Mods, Plugins, Modpacks & Bedrock Add-ons

PocketMC includes a built-in content browser and add-on management engine for both Java and Bedrock Edition servers.

---

## 🛒 Integrated Marketplace Browsers

PocketMC provides native in-app browsing and installation from major mod and plugin repositories:

- **Modrinth**: Browse and install server-side Fabric, Forge, NeoForge, Quilt mods, and Paper/Purpur plugins with real-time dependency resolution.
- **CurseForge**: Connect your CurseForge API key in **App Settings** to search and install from the full CurseForge catalog.
- **Modpacks (`.mrpack`, Forge, NeoForge, Fabric)**: Full support for importing `.mrpack` files or zipped server packs. PocketMC unpacks the modpack, validates overrides, fetches dependencies, and configures the environment safely.
- **Bedrock Add-ons**: Ingest and unpack `.mcpack`, `.mcaddon`, and `.zip` behavior/resource packs into Bedrock Dedicated Server instances, automatically updating `world_behavior_packs.json` and `world_resource_packs.json`.

---

## 🔍 Add-on Inventory & Metadata Scanner

PocketMC actively scans the `mods/` and `plugins/` folders to generate rich metadata:

- **Loader Compatibility**: Scans internal JAR metadata (`fabric.mod.json`, `neoforge.mods.toml`, `mods.toml`, `plugin.yml`, `paper-plugin.yml`) to display mod name, version, authors, and compatibility tags.
- **Side Support Classification**: Classifies whether an add-on is `Server-only`, `Client-only`, or `Dual-sided` (both client and server required).
- **Incompatible Add-on Badges**: Warns when a plugin or mod does not match the active server loader or Minecraft version.

---

## ⚡ Add-on Management Features

### 1. Non-Destructive Enable / Disable (Toggling)
Want to test a server without a specific mod without deleting it?
- Toggle any mod or plugin **Off** in the Add-ons tab.
- PocketMC safely excludes the file from the server runtime (using `.disabled` staging) without wiping the mod's configuration folder. Toggle it back **On** at any time.

### 2. Automated Add-on Update Checker
- PocketMC scans installed mods/plugins against Modrinth/CurseForge fingerprints and notifies you when newer compatible versions are available.
- **Auto-Update Addons on Startup**: Optionally enable auto-updating in server settings to keep plugins and mods updated automatically upon server launch.

### 3. Path Traversal & Extraction Safety
- Mod and modpack installations run through PocketMC's strict `PathSafety` and `SafeZipExtractor` validators.
- Malicious archives attempting Zip Slip attacks or directory traversal outside the server directory are intercepted and blocked immediately.
