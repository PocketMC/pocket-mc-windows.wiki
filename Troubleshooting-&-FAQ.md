# Troubleshooting & FAQ

This page addresses common questions and solutions for issues you might encounter while hosting servers with PocketMC.

---

## ❓ Frequently Asked Questions

### Q: Does PocketMC host my servers in the cloud?
**A:** No. PocketMC is a **local-first** Windows application. Your servers, worlds, and files run entirely on your local machine using your CPU, RAM, and storage. Remote access and Playit.gg tunnels simply expose your local server securely over the internet.

### Q: Do I need to install Java manually?
**A:** No! PocketMC includes automated Adoptium Java provisioning for Java 8, 11, 17, 21, and 25. It automatically detects the required Java version for your selected Minecraft version.

### Q: Can my friends join if they are on mobile or console?
**A:** Yes! When creating a Java server (Paper or Fabric), enable **Bedrock Cross-Play (Geyser & Floodgate)**. PocketMC will configure the Bedrock bridge automatically so mobile, console, and Bedrock PC players can join.

---

## 🛠️ Troubleshooting Common Issues

### 1. "Port 25565 is already in use"
- **Cause:** Another Minecraft server, background Java process, or service is using the port.
- **Solution:** 
  1. Open the **Ports Map** page in PocketMC to identify active bindings.
  2. If a background orphaned server is running, use PocketMC's **Kill Server** option.
  3. Alternatively, change the server's port in **Server Settings > Gameplay & Network** to another number (e.g. `25566`).

### 2. Bedrock players on the same PC cannot connect ("Unable to connect")
- **Cause:** Windows UWP network isolation blocks Minecraft Bedrock from accessing `127.0.0.1`.
- **Solution:** In PocketMC, go to **Settings > Diagnostics** and click **Enable UWP Loopback**.

### 3. Server crashes immediately upon launch
- **Cause:** Modloader version mismatch, incompatible Java runtime, or out-of-memory error.
- **Solution:**
  1. Check the **Console** tab for crash trace messages.
  2. Ensure the allocated RAM under **Server Settings > Performance** does not exceed your available physical RAM.
  3. If you recently updated Minecraft versions, try restoring the pre-update snapshot from the **Backups** tab.

### 4. Playit.gg tunnel says "Offline" or "Claim Required"
- **Cause:** The local Playit agent was disconnected or the claim code expired.
- **Solution:** Navigate to the **Tunnels** page in PocketMC, click **Reconnect Agent**, and complete the linking step on playit.gg.

---

## 💬 Getting Further Help

If you encounter an issue not covered here:
- **Discord Support**: Join our active community on [Discord](https://discord.gg/wJHJy64sR4) for live help.
- **Report a Bug**: Submit an issue on the [PocketMC GitHub Issues](https://github.com/PocketMC/pocket-mc-windows/issues) page with your generated diagnostic bundle.
