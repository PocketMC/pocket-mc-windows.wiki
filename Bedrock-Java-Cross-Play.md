# Bedrock ↔ Java Cross-Play (Geyser & Floodgate)

Cross-play allows players on **Minecraft Bedrock Edition** (Mobile / iOS / Android, Windows 10/11, Xbox, PlayStation, Nintendo Switch) to join and play on a **Minecraft Java Edition** server seamlessly.

PocketMC integrates native, automated provisioning for **Geyser** and **Floodgate**.

---

## ⚡ How It Works

- **Geyser**: Acts as a translator proxy. It converts Minecraft Java network packets and protocols into Bedrock packets in real-time, allowing Bedrock clients to join Java servers without modifying the client game.
- **Floodgate**: Enables Bedrock players to join without needing to own a paid Java Edition account, automatically generating Bedrock player UUIDs and linking identities.

---

## 🚀 One-Click Cross-Play Setup

When creating a Java server (Paper or Fabric):

1. Toggle **Enable Bedrock Cross-Play (Geyser & Floodgate)** in the New Instance creation wizard.
2. PocketMC downloads the matching build of Geyser and Floodgate plugins/mods for your selected server version and loader.
3. PocketMC automatically:
   - Configures the Geyser Bedrock listener port (default `19132` UDP).
   - Patches the Geyser config to link with Floodgate authentication.
   - Adds the Bedrock UDP port to the **Ports Map** and provisions a Playit.gg Bedrock tunnel if Playit is enabled.

> [!NOTE]
> If cross-play fails to install during creation (e.g., due to an unsupported snapshot version), the core Java server creation still succeeds, and Geyser can be added or updated later from **Server Settings > Bedrock Cross-Play**.

---

## 🎮 How Players Connect

- **Java Players**: Connect to the standard Java address or Playit Java tunnel (e.g., `pocketmc-myserver.gl.joinmc.link:25565`).
- **Bedrock Players**: Add the server under the **Servers** tab in Bedrock Edition using the Bedrock IP and port (default `19132` or the Playit Bedrock tunnel port).

---

## 👥 Player & Permissions Management

PocketMC’s **Player Management Panel** is fully Geyser-aware:
- Displays Bedrock players with custom prefix identifiers (`.` or `*`).
- Allows banning, unbanning, making operator (OP), or whitelisting Bedrock players just like standard Java players.
