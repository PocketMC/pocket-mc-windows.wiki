Here is the updated roadmap. I have moved several items to **Completed** based on the current state of the codebase (e.g., dependency resolution, update checking, Ollama integration, and secure remote tunneling).

I have also added a completely new section at the bottom for **Architecture & Tech Debt** and **New Product Suggestions** based on the recent senior-level audit of the codebase to ensure long-term stability and security.

---

# PocketMC Roadmap

This roadmap tracks completed, in-progress, planned, and experimental work for PocketMC.

PocketMC’s goal is simple:

> Make local Minecraft server hosting on Windows feel safe, understandable, and friend-ready without forcing users through terminals, random tutorials, manual port chaos, or Java version misery.

---

## Status guide

* ✅ Completed
* 🟡 Partial / in progress
* ⏳ Planned
* 🧪 Research / needs validation
* ❌ Removed / not planned

---

# ✅ Completed

## App foundation

* [x] Replace Inno Setup with Velopack for app packaging and auto-update support
* [x] Full UI/UX refactor
* [x] Fix navigation flow issues
* [x] Improve layout consistency
* [x] Add Playit / agent connection page during first-time setup after root directory selection
* [x] App-local runtime architecture
* [x] Tray integration
* [x] Windows toast notifications
* [x] Theme settings
* [x] Mica UI settings for supported Windows versions
* [x] Background service / tray hybrid mode
* [x] Windows startup integration
* [x] Run servers without keeping the full app window open

## Server creation and lifecycle

* [x] Java server support
* [x] Vanilla
* [x] Paper
* [x] Fabric
* [x] Forge
* [x] NeoForge


* [x] Bedrock Dedicated Server hosting support
* [x] PocketMine-MP support
* [x] Auto Java version detection
* [x] Java compatibility validation
* [x] Managed Java runtimes
* [x] Java 8
* [x] Java 11
* [x] Java 17
* [x] Java 21
* [x] Java 25


* [x] Managed PHP runtime for PocketMine-MP
* [x] Start / stop / restart / kill server controls
* [x] Crash detection
* [x] Auto-restart with backoff
* [x] Graceful shutdown using RCON when available
* [x] Console fallback shutdown
* [x] Port preflight checks and recovery messaging

## Playit.gg tunneling

* [x] Replace manual Playit integration with automated agent-based setup flow
* [x] Automatic Playit agent provisioning
* [x] Agent claim / setup flow
* [x] Existing tunnel discovery
* [x] Automatic tunnel creation when possible
* [x] Public tunnel address display
* [x] Handling for:
* [x] Invalid tokens
* [x] Offline agents
* [x] Claim-required state
* [x] Tunnel limits



## Bedrock ↔ Java cross-play

* [x] Integrate Geyser
* [x] Integrate Floodgate
* [x] One-click enable toggle
* [x] Patch Geyser Bedrock listener port before launch

## Backups, cloud sync, and recovery

* [x] Manual backups
* [x] Scheduled backups
* [x] One-click restore
* [x] Backup retention pruning
* [x] Locked-file-tolerant backup creation
* [x] Safe ZIP extraction during restore
* [x] External backup-folder replication
* [x] Native Google Drive backup integration
* [x] Native Dropbox backup integration
* [x] Native OneDrive backup integration
* [x] OAuth account connection flow & token handling
* [x] Resilient upload policies and progress tracking
* [x] Backup metadata / history viewer
* [x] Backup health warnings

## Add-ons, plugins, and marketplace

* [x] Modrinth browser support
* [x] CurseForge browser support with user-provided API key
* [x] Poggit / PocketMine plugin integration
* [x] Bedrock `.mcpack`, `.mcaddon`, and `.zip` local add-on installation
* [x] Bedrock behavior/resource pack registration in world JSON files
* [x] Marketplace dependency resolution where upstream metadata supports it
* [x] Modpack parser and import improvements
* [x] Safer uninstall flow for mods/plugins/add-ons *(Moved from In Progress)*
* [x] Version compatibility warnings before install *(Moved from In Progress)*
* [x] Installed content update checker *(Moved from In Progress)*

## Server instance upgrades & importer

* [x] Import existing server folders (Vanilla, Paper, Fabric, Forge, NeoForge, Bedrock, PocketMine)
* [x] Detect server type automatically
* [x] Graceful version update flow for existing server instances
* [x] Pre-update backup requirement
* [x] Compatibility check before updating
* [x] Rollback to previous server version / snapshot
* [x] Update Java runtime if the new Minecraft version needs it
* [x] Warn about plugins/mods that may break after update

## Player and permissions panel

* [x] Online player list & UUID mapping
* [x] Operators management
* [x] Whitelist management
* [x] Ban list and IP ban list management
* [x] Kick / Ban player actions
* [x] Geyser/Floodgate-aware identity display

## Server properties editor

* [x] Friendly grouped editor for `server.properties`
* [x] Gameplay, World, Network, Performance, and Security sections
* [x] Validate ports, booleans, numbers, and unsupported values
* [x] Explain each setting in beginner-friendly language

## Simple Voice Chat automation

* [x] Detect Simple Voice Chat mod/plugin
* [x] Detect or pre-generate voice chat config
* [x] Detect configured UDP port
* [x] Create Playit Simple Voice Chat tunnel where supported
* [x] Patch config safely when needed

## Console, logs, diagnostics, & remote access

* [x] Sanitized console output
* [x] Console log buffering & session log file generation
* [x] Player count parsing & online player name tracking
* [x] Dependency health dashboard (Playit, Adoptium, Modrinth)
* [x] Diagnostic reporting / support data bundle generation
* [x] Local network / Bedrock loopback helper using `CheckNetIsolation.exe`
* [x] Local web dashboard (Instance overview, console viewer, controls)
* [x] Mobile responsive UI for the web dashboard
* [x] Local remote-control API & WebSocket streams
* [x] Secure remote access via Cloudflare Quick Tunnels or Playit HTTPS tunnels *(New)*
* [x] Discord DM notifications for Remote Dashboard URL status *(New)*

## AI analytics

* [x] AI-based server analytics
* [x] Session / event summarization
* [x] Player activity insights from logs
* [x] Smart recommendations from logs
* [x] Multiple AI providers (Google Gemini, OpenAI, Anthropic Claude, Mistral AI, Groq)
* [x] Ollama / compatible local endpoint support *(New)*

---

# 🟡 In progress / partial

## Server analytics dashboard

* [x] CPU / RAM monitoring foundation
* [ ] RAM usage graph
* [ ] CPU usage graph
* [ ] TPS monitoring
* [ ] Player activity timeline
* [ ] Crash frequency chart
* [ ] Disk usage tracking
* [ ] Backup size history
* [ ] Per-instance performance summary

## One-click “Fix My Server” & Connectivity Doctor

* [x] Auto-suggest fixes for some startup and port issues
* [x] Port Probe & local port open checks
* [x] Playit tunnel target port mismatch checks
* [ ] Detect common config mistakes
* [ ] Detect missing or broken server files
* [ ] Detect plugin/mod loader mismatch
* [ ] Detect missing mod/plugin dependencies
* [ ] Repair common errors automatically
* [ ] Generate a clear fix report before applying changes

## Marketplace and content management

* [x] Local Bedrock add-on installation
* [ ] Bedrock add-on marketplace browsing through CurseForge where supported
* [ ] Pre-install backup prompt for risky changes
* [ ] Modpack update synchronization (safely updating without wiping user data) *(New)*

## Reduce clicks for key actions

* [ ] One-click start from dashboard
* [ ] One-click backup from dashboard
* [x] One-click open console
* [x] One-click copy public address
* [x] Quick action menu on instance cards
* [ ] Keyboard shortcuts for common actions
* [ ] Pin favorite actions per instance

## Java runtime downloader improvements

* [x] Change runtime provisioning priority from Java 8 → 25 to Java 25 → 8 when preferred
* [x] Download only the required Java version by default
* [x] Optional “install all runtimes” button
* [ ] Runtime repair button
* [x] Runtime uninstall button
* [x] Better progress UI for large runtime downloads
* [ ] Per-instance runtime health indicator

## Error handling and alerts

* [x] Better user-facing error messages
* [x] Structured error codes
* [x] “Copy error report” button
* [x] Better crash alerts
* [x] Better tunnel failure alerts
* [x] Better marketplace/API failure alerts
* [ ] Clear next-step suggestions for every major failure
* [ ] “Open related settings” action from error dialogs

---

# ⏳ Planned

## Friend Join Wizard

Goal: make sharing a server with friends stupidly simple, because apparently “what IP do I use?” remains one of civilization’s unsolved problems.

* [ ] Single “Share Server” button
* [ ] Copy Java Edition join address
* [ ] Copy Bedrock Edition join address
* [ ] Show LAN address
* [ ] Show public Playit address
* [ ] QR code for mobile sharing
* [ ] Copy invite message
* [ ] Detect whether Java, Bedrock, cross-play, and voice chat are correctly exposed
* [ ] Warn when the server is only available locally
* [ ] Run quick connectivity checks before showing the invite as ready

## Custom server support

* [ ] Custom server JAR support
* [ ] Custom startup command support
* [ ] Custom server type profile
* [ ] Manual runtime selection

## First-time setup wizard

* [ ] Quick server creation flow
* [ ] Pre-configured templates (Vanilla survival, Paper performance, Modded Fabric, Cross-play, etc.)
* [ ] Beginner-friendly descriptions
* [ ] Recommended RAM and port defaults
* [ ] Optional Playit setup during onboarding
* [ ] Optional backup schedule during onboarding

## World Safety Center

* [ ] Dedicated backup and restore dashboard
* [ ] Manual restore points (Pre-update, pre-plugin install)
* [ ] Backup verification & size trends
* [ ] Clear warning when a world has not been backed up recently
* [ ] One-click rollback after failed update or risky change

---

# 🛠️ Architecture & Tech Debt (New)

Goal: Decouple domain logic from infrastructure to ensure the app remains maintainable, secure, and open-source friendly as features expand.

* [ ] **Decouple Event Orchestration**: Implement an Event Bus / MediatR pattern so UI actions and infrastructure (like Discord DMs and Tunnels) don't bloat classes like `RemoteControlCoordinator`.
* [ ] **Refactor AI API Client**: Resolve OCP (Open-Closed Principle) violations in `AiApiClient` by extracting provider logic into an `IAiProvider` strategy pattern.
* [ ] **Refactor Tunnel Service**: Break down `TunnelService.cs` into a strict state machine to handle Playit resolution rather than complex procedural nesting.
* [ ] **Process Memory Auditing**: Fix potential memory leaks in `ServerProcessManager` where historical/crashed processes linger indefinitely without explicit cleanup.
* [ ] **Security Review**: Remove pseudo-entropy from DPAPI encryption (`DataProtector.cs`) and migrate raw Discord Key handling to a secure backend relay/OAuth to prevent token exposure.

---

# 🧪 Research / future ideas

## Advanced Web Dashboard Features (New)

* [ ] Live interactive RAM/CPU charts on the web interface.
* [ ] Mobile-friendly add-on / plugin installation from the browser.
* [ ] Multi-user remote access with role-based permissions (Admin vs. Moderator).

## Advanced Discord integration

* [ ] Discord bot setup wizard
* [ ] Minecraft ↔ Discord chat relay
* [ ] Console logs sync
* [ ] Admin alerts (Crash, RAM, CPU, Backup, Players)
* [ ] Slash commands (`/status`, `/start`, `/stop`, `/players`)

## Performance optimizer

* [ ] Auto JVM flag tuning
* [ ] RAM recommendation based on server type and player count
* [ ] CPU-aware configuration
* [ ] Paper/Purpur config recommendations
* [ ] View distance / simulation distance suggestions
* [ ] Plugin/mod performance warnings
* [ ] Explain every applied optimization before changing files

## Safe test launch / sandbox flow

* [ ] Test plugin/mod changes before applying to the real server
* [ ] Launch temporary validation instance
* [ ] Detect startup crash & missing dependencies
* [ ] Apply changes only after validation

---

# ❌ Removed or merged ideas

* [x] Merge “AI Based Server Analytics” and “Advanced AI Insights” into one AI analytics section
* [x] Merge generic “better alerts” into Error Handling and Alerts
* [x] Treat native cloud backups separately from external sync-folder backup replication *(Completed)*
* [x] Keep Playit.gg as the built-in public access path instead of adding random tunnel providers too early
* [x] Avoid full cloud hosting unless PocketMC becomes a different product
* [x] Avoid account systems until remote/cloud features require them
* [x] Avoid Docker-first architecture because PocketMC is intentionally Windows-native and local-first