# Architecture & Developer Guide

PocketMC Windows is engineered following strict **Clean Architecture** principles across 5 production projects and 5 dedicated test projects in .NET 8.

---

## 🏛️ Clean Architecture Layers

```mermaid
graph TD
    Desktop["PocketMC.Desktop (WPF / Wpf.Ui Presentation)"] --> Application["PocketMC.Application (Use Cases & Policies)"]
    Desktop --> Domain["PocketMC.Domain (Models & Core Contracts)"]
    Desktop --> Infrastructure["PocketMC.Infrastructure (External Services)"]
    Desktop --> RemoteControl["PocketMC.RemoteControl (Embedded Web API)"]
    
    RemoteControl --> Application
    RemoteControl --> Domain
    RemoteControl --> Infrastructure
    
    Infrastructure --> Application
    Infrastructure --> Domain
    
    Application --> Domain
```

### Layer Responsibilities

| Project | Responsibility | Dependencies |
|---|---|---|
| **`PocketMC.Domain`** | Enterprise business models, enums, value objects, path traversal validators (`PathSafety`), and archive extraction contracts (`SafeZipExtractor`). | *Zero external dependencies. Completely UI-agnostic.* |
| **`PocketMC.Application`** | Core business workflows, service contracts (`ILlmProviderFactory`, `IGeyserDetector`, `IProcessManager`), and policy validators (`ModpackOverridePolicy`, `MarketplaceDownloadPolicy`). | `PocketMC.Domain` |
| **`PocketMC.Infrastructure`** | Concrete external implementations: Adoptium Java provisioning, Cloud backups (Google Drive, Dropbox, OneDrive), AI clients, server process managers, port diagnostic probes, DPAPI encryption, and telemetry. | `PocketMC.Application`, `PocketMC.Domain` |
| **`PocketMC.RemoteControl`** | Embedded ASP.NET Core web server, REST API endpoints, WebSocket live console streaming, pairing authorization, rate limiting, and tunnel providers. | `PocketMC.Application`, `PocketMC.Domain`, `PocketMC.Infrastructure` |
| **`PocketMC.Desktop`** | WPF presentation layer (`Wpf.Ui`), MVVM ViewModels, XAML pages, window chrome, system tray, and DI composition (`Composition/ServiceCollectionExtensions.cs`). | All layers |

---

## 📦 Dependency & Build Standards

- **Central Package Management (CPM)**: Package versions are strictly controlled in `Directory.Packages.props`. Individual `.csproj` files must never contain `<Version>` tags on `<PackageReference>`.
- **Single Source of Truth (`pocketmc.yml`)**: Version numbers, release channels, backend proxy endpoints, and community URLs are loaded dynamically from `pocketmc.yml`.
- **Nullable & Strict Warnings**: `Directory.Build.props` enforces C# 12 nullable reference types and treats warnings as errors (`<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`).

---

## 🧪 Testing Architecture

Tests strictly mirror the production layers using **xUnit** and **Moq**:

- **`PocketMC.Domain.Tests`**: Pure unit tests for path validation, checksum algorithms, and domain models.
- **`PocketMC.Application.Tests`**: Tests use case workflows and security policies with mocked dependencies.
- **`PocketMC.Infrastructure.Tests`**: Tests backup pipelines, OAuth flows, Adoptium provisioning, and port probes using isolated fixtures (`PortReliabilityTestWorkspace`, `TestSourceFileResolver`).
- **`PocketMC.RemoteControl.Tests`**: Tests ASP.NET Core endpoints, authentication middleware, and WebSocket streaming.
- **`PocketMC.Desktop.Tests`**: Tests ViewModels, navigation, and dialog workflows.

```text
Test Pass Rate: 100% (680 / 680 active tests passing)
```

---

## 🛠️ Building & Running Locally

### Prerequisites
- Windows 10 (1809+) or Windows 11
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Visual Studio 2022 (with *.NET desktop development* workload) or JetBrains Rider

### Build Commands

```bash
# Clone the repository
git clone https://github.com/PocketMC/pocket-mc-windows.git
cd pocket-mc-windows

# Restore dependencies
dotnet restore

# Build solution
dotnet build

# Run all automated tests
dotnet test

# Launch the desktop application
dotnet run --project PocketMC.Desktop/PocketMC.Desktop.csproj
```
