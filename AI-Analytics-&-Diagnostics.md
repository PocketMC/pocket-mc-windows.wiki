# AI Analytics, Summaries & Diagnostics

PocketMC integrates AI-powered analytics to turn messy console logs into clear, actionable server session reports.

---

## 🤖 AI Session Summaries

Running a Minecraft server generates thousands of raw log lines. PocketMC uses Large Language Models (LLMs) to automatically generate executive summaries of your gaming sessions:

- **Player Activity**: Who joined, who left, peak play times, and major accomplishments or milestones.
- **Notable In-Game Events**: Boss defeats, deaths, PvP encounters, explosions, and achievements.
- **Server Health & Performance**: Chat spam warnings, lag spikes, chunk loading bottlenecks, and TPS anomalies.
- **Smart Recommendations**: Concrete advice on config adjustments or mods causing performance drops.

---

## 🔌 Supported AI Providers

PocketMC supports a wide range of leading AI providers using a flexible strategy architecture:

| Provider | Supported Models | Endpoint Support |
|---|---|---|
| **Google Gemini** | `gemini-1.5-flash`, `gemini-1.5-pro`, `gemini-2.0-flash` | Cloud API (Google AI Studio key) |
| **OpenAI** | `gpt-4o`, `gpt-4o-mini`, `gpt-4-turbo` | Cloud API |
| **Anthropic Claude** | `claude-3-5-sonnet`, `claude-3-haiku` | Cloud API |
| **Mistral AI** | `mistral-large`, `mistral-small` | Cloud API |
| **Groq** | `llama-3.3-70b-versatile`, `mixtral-8x7b-32768` | Ultra-fast cloud inference |
| **Ollama / Local** | `llama3`, `mistral`, `deepseek-r1`, custom models | 100% local endpoint (`http://localhost:11434`) |

> [!NOTE]
> **Privacy & Sanitization**: Before server logs are submitted to any AI model, PocketMC's preprocessing pipeline automatically scrubs IP addresses, email addresses, system paths, and repetitive command noise.

---

## 🔔 Interactive Windows Toast Notifications

When an AI session summary completes in the background:
- PocketMC triggers a native Windows toast notification.
- Clicking **View** on the toast brings PocketMC to the foreground, opens the target server's settings, and displays the formatted markdown summary with syntax highlighting and emoji callouts.

---

## 🩺 System Diagnostics & Health Bundles

PocketMC includes built-in diagnostic tools to help troubleshoot server problems:

- **Port Probe Tool**: Evaluates TCP and UDP socket availability, identifying hidden background processes blocking ports `25565`, `19132`, or `24454`.
- **Dependency Health**: Monitors runtime readiness (Adoptium Java versions, PHP PM5, Playit agent).
- **Diagnostic Bundles**: Generates a sanitized diagnostic zip archive containing environment details and anonymized logs to attach when reporting bugs on GitHub or Discord.
