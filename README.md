# DriverMasterPro

**Windows Driver Management, Installation & Update Platform**

[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](https://microsoft.com)
[![C# 14](https://img.shields.io/badge/C%23-14-239120?logo=csharp&logoColor=white)](https://microsoft.com)
[![Platform Windows](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)](https://microsoft.com)
[![UI WPF](https://img.shields.io/badge/UI-WPF-512BD4)](https://microsoft.com)
[![Status Early Development](https://img.shields.io/badge/Status-Early_Development-orange)](#3-driver-management-roadmap)

> **Development Status:** `v0.2 Foundation — Early Development`  
> ⚠️ **Current Safety Boundary:** The current v0.2 release is strictly **read-only**. It inventories devices and saves local scan history, and does **not** yet download, install, update, disable, or remove drivers.

---

DriverMasterPro is an independent Windows desktop application focused on discovering, managing, installing, and updating hardware drivers safely and transparently.

Its primary mission is to help Windows users identify outdated or missing drivers, find compatible driver packages, verify their integrity, and perform controlled installation and update operations.

---

## 🌍 Language Support

The application is designed to support five interface languages.

| Language | Display Name | Interface |
| :--- | :--- | :--- |
| 🇩🇪 German | Deutsch | Default |
| 🇲🇦 Arabic | العربية | Right-to-Left (RTL) |
| 🇬🇧 English | English | Supported |
| 🇫🇷 French | Français | Supported |
| 🇪🇸 Spanish | Español | Supported |

### Localization Principles
- German is the default interface language.
- Arabic supports right-to-left (RTL) layout.
- Users can select their preferred interface language.
- Diagnostic and driver-management terminology remains consistent across languages. *(Note: Diagnostic catalog text is currently available in German and Arabic.)*

---

## 1. Primary Mission

The main objective of DriverMasterPro is safe and reliable Windows driver management. The project is being developed around the complete driver-management lifecycle:

1. **Discover** — Identify connected hardware and installed drivers.
2. **Analyze** — Inspect driver versions, device status, and compatibility information.
3. **Find** — Identify suitable driver packages from trusted sources.
4. **Download** — Retrieve the selected driver package.
5. **Verify** — Validate package integrity and digital signatures.
6. **Install** — Perform controlled driver installation with user approval.
7. **Update** — Replace outdated drivers with compatible versions.
8. **Recover** — Support backup, restoration, and rollback workflows.

The objective is to make driver management understandable, traceable, and user-controlled.

---

## 2. Current Foundation (v0.2)

The current application foundation includes:

- **Hardware Discovery:** Read-only Plug-and-Play device discovery through Windows Management Instrumentation (WMI), structured collection of device properties, and configuration inspection.
- **Diagnostic Foundation:** Rule-based triage using Windows `ConfigManagerErrorCode` and WMI status signals, explicitly distinguishing confirmed signals from inconclusive or unavailable (`Unknown`) results.
- **Local Data Management:** SQLite database integration with local scan history stored at:
  ```text
  %LOCALAPPDATA%\DriverMasterPro\driver-master.db
  ```
- **Desktop Interface:** Windows Presentation Foundation (WPF) with a multilingual interface foundation (German default, Arabic RTL support).
- **Offline Architecture:** Local device discovery, diagnostics, and database storage with no cloud account required.

---

## 3. Driver Management Roadmap

The following capabilities represent the intended product direction. Planned features are not presented as implemented functionality.

| Capability | Status |
| :--- | :--- |
| Hardware Discovery | ✅ Implemented |
| Installed Driver Inspection | 🏗️ Foundation |
| Driver Version Comparison | 📋 Planned |
| Missing Driver Detection | 📋 Planned |
| Outdated Driver Detection | 📋 Planned |
| Trusted Driver Source Search | 📋 Planned |
| Driver Package Download | 📋 Planned |
| Digital Signature Verification | 📋 Planned |
| Package Integrity Validation | 📋 Planned |
| Hardware Compatibility Validation | 📋 Planned |
| Controlled Driver Installation | 📋 Planned |
| Driver Update | 📋 Planned |
| Driver Backup & Restore | 📋 Planned |
| Safe Driver Rollback | 📋 Planned |
| Driver Removal | 🔭 Future Consideration |

---

## 4. Security & Safety

Driver installation and updating can affect system stability and hardware functionality. Security is therefore a core engineering requirement.

The planned driver-management workflow follows these principles:
- **Trusted Sources:** Prefer official hardware manufacturer sources and verified distribution channels.
- **Digital Verification:** Check driver package signatures and integrity before installation.
- **Compatibility Validation:** Evaluate hardware identifiers, Windows versions, architecture, and package applicability.
- **User Authorization:** Require explicit user confirmation before system-level operations.
- **Traceability:** Record download, verification, installation, and update results.
- **Recovery:** Design backup and rollback procedures to reduce the risk of unsuccessful updates.

> No unverified driver package should be treated as safe merely because it matches a device name.

---

## 5. Diagnostic Limitations

Windows device properties do not always provide sufficient evidence to establish the physical identity, health, or operational condition of a device. DriverMasterPro therefore applies the following rules:

- `ConfigManagerErrorCode` alone does not establish a complete root-cause diagnosis.
- A reported code of `0` is shown as healthy only when the accompanying WMI status is absent or `OK`.
- `PNPDeviceID` is used as an inventory key when non-empty, but it does not independently prove physical device identity across scans. Missing IDs are stored as scan-specific observations.
- Missing problem codes, unmapped codes, and conflicting status evidence are represented as **Unknown**, never assumed healthy.
- `Warning` and `Critical` are application triage labels, not severity values supplied by Windows.

---

## 6. Architecture & Technology Stack

| Component | Technology | Status |
| :--- | :--- | :--- |
| Desktop Interface | WPF | ✅ Implemented |
| Programming Language | C# 14 | ✅ Implemented |
| Framework | .NET 10 | ✅ Implemented |
| Hardware Discovery | WMI | ✅ Implemented |
| Local Persistence | SQLite | ✅ Implemented |
| Unit Testing | Fake Inventory Provider | ✅ Implemented |
| Live WMI Integration Tests | Windows Hardware | 🛠️ Manual |
| Driver Management Engine | To be developed | 📋 Planned |
| Local AI Assistance | Local inference | 🔬 Research / Not Started |

---

## 7. Testing

DriverMasterPro separates hardware-independent automated unit tests from live, hardware-dependent integration tests.

### Unit Tests
Unit tests use a controlled Fake Inventory Provider to validate scanner logic, database transactions, localization, and diagnostics (an empty inventory is valid at the unit level):
```powershell
dotnet test .\tests\DriverMasterPro.Tests\DriverMasterPro.Tests.csproj -c Release
```

### Integration Tests
Integration tests exercise live Windows device discovery through WMI and assert a non-empty hardware inventory. This project is excluded from the main solution (`.sln`) and CI pipelines and must be run manually on Windows hardware:
```powershell
dotnet test .\tests\DriverMasterPro.IntegrationTests\DriverMasterPro.IntegrationTests.csproj -c Release
```

---

## 8. Getting Started

### Prerequisites
- Windows 10 or Windows 11 (x64)
- [.NET 10 SDK](https://microsoft.com) (`10.0.100` or later)
- Visual Studio 2026 or Visual Studio Code *(optional)*

### Clone, Build, and Run
```powershell
git clone https://github.com/grfzx0-star/DriverMasterPro.git
cd DriverMasterPro

dotnet restore
dotnet build .\DriverMasterPro.csproj -c Release
dotnet run --project .\DriverMasterPro.csproj -c Release
```

---

## 9. Development Principles

- **Safety First:** System-level driver operations require dedicated validation and authorization.
- **Transparency:** Clearly distinguish verified information from assumptions and unknown states.
- **Local-First:** Keep application data and supported operations under user control.
- **Evidence-Driven:** Validate functionality through reproducible tests and recorded results.
- **Maintainability:** Prefer modular, testable components over unnecessary architectural complexity.
- **Finish First, Optimize Later:** Complete and verify core functionality before expanding the feature set.

---

## 10. Disclaimer

DriverMasterPro is an independent software development project. It is not affiliated with, endorsed by, or associated with Microsoft or any hardware manufacturer.

This repository currently provides a source-code foundation rather than a signed installer. It does not yet perform driver downloading, automatic installation, updates, or AI-powered diagnostics. Build and test on a non-critical machine first.
