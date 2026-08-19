# Networking, Tunnels & Public Access

Hosting a Minecraft server from a home network traditionally requires messing with router port forwarding, static IP allocation, and dynamic DNS. PocketMC eliminates these hurdles using automated **Playit.gg tunnels** and intelligent port diagnostics.

---

## 🌐 Playit.gg Tunnel Provisioning

[Playit.gg](https://playit.gg) is a secure, global reverse proxy service designed specifically for game servers. PocketMC integrates the Playit agent directly into the application.

### Why Use Playit.gg with PocketMC?

- **Zero Port Forwarding**: No need to log into your home router or expose your real public IP address.
- **DDoS Protection**: Traffic routes through Playit’s global anycast network before reaching your machine.
- **Automated Lifecycle**: PocketMC provisions, updates, and manages the local `playit` agent executable automatically.

### Setting Up Playit.gg in 2 Steps

1. Navigate to the **Tunnels** page in PocketMC.
2. Click **Connect Agent** to generate a claim code, link your account on playit.gg, and PocketMC will automatically detect and manage your tunnels.

When your Minecraft server starts, PocketMC matches the server port and creates or attaches a public domain name (e.g. `pocketmc-myserver.gl.joinmc.link`).

---

## 🗺️ Interactive Ports Map

The **Ports Map** page in PocketMC gives a complete visual overview of every active network port on your system:

- **Local Port Bindings**: View local port numbers (e.g. `25565` for Java, `19132` for Bedrock, `24454` for Voice Chat, `25580` for Remote Dashboard).
- **Public Tunnel Status**: See associated public tunnel hostnames, ping latencies, and connection health in real time.
- **Conflict Resolution**: If two servers or background apps attempt to bind to the same port, PocketMC identifies the conflict and assists you in changing the port with one click.

---

## 🎙️ Simple Voice Chat Automation

The **Simple Voice Chat** mod/plugin enables proximity voice communication in Minecraft. Because Voice Chat requires a separate UDP port, manual configuration is often frustrating.

### How PocketMC Automates Voice Chat:

1. **Auto-Detection**: PocketMC detects the Simple Voice Chat JAR file in `mods/` or `plugins/`, config files, or startup logs.
2. **Port Extraction**: Automatically parses the configured UDP voice port (default: `24454`).
3. **UDP Tunnel Allocation**: Automatically provisions a corresponding UDP tunnel via Playit.gg so external players can talk without configuring their routers.
4. **Config Synchronization**: Patches the server's `voicechat.properties` or YAML configuration to match the public tunnel port when needed.

---

## 🔄 Windows UWP Bedrock Loopback Fix

By default, the Windows Sandbox security model isolates Universal Windows Platform (UWP) apps — including Minecraft Bedrock Edition from the Microsoft Store — preventing them from connecting to `localhost` (`127.0.0.1`) servers hosted on the same PC.

PocketMC includes a built-in **UWP Loopback Exemption Helper**:
- Under **Settings > Diagnostics** or during Bedrock server setup, click **Enable UWP Loopback**.
- PocketMC safely registers an exemption for the Minecraft Bedrock application package using `CheckNetIsolation.exe`.
- Bedrock players can then connect to their own local server using `127.0.0.1` immediately.
