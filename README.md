

## **Transparent Windows Driver Diagnostics**

DriverMasterPro is an independent Windows desktop application designed to discover, inspect, and diagnose connected hardware devices through Windows Management Instrumentation (WMI).


![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-14-239120?logo=csharp&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)
![UI](https://img.shields.io/badge/UI-WPF-512BD4)
![Status](https://img.shields.io/badge/Status-Early_Development-orange)

The project focuses on transparent device information, structured diagnostics, local data management, and user-controlled operations.

# Badge als XML laden
[xml]$badge = Invoke-RestMethod -Uri "https://shields.io"

# Namespace-Manager einrichten
$ns = New-Object System.Xml.XmlNamespaceManager($badge.NameTable)
$ns.AddNamespace("svg", "http://www.w3.org/2000/svg")

# Textknoten aus dem SVG auslesen
$badge.SelectNodes("//svg:text", $ns) | Select-Object -ExpandProperty "#text" -Unique


> **Development status:** `v0.2 Foundation — Early Development`

---

## 1. Project Philosophy

DriverMasterPro follows three core principles:

- **Transparency:** Present device information and diagnostic findings without overstating detection accuracy.
- **Safety:** Keep device discovery and diagnostics strictly separate from potentially disruptive driver operations.
- **Local-first:** Store application data locally and avoid unnecessary cloud dependencies.

The project prioritizes reliability, verifiable results, and maintainable engineering over premature feature expansion.

---

## 2. Current Features

The current foundation includes:

- **Windows Hardware Discovery:** Read-only Plug-and-Play (PnP) device discovery through WMI.
- **Structured Inventory:** Detailed device properties and status inspection.
- **Rule-Based Diagnostics:** Local triage based on Windows `ConfigManagerErrorCode` and WMI status signals.
- **Local Persistence:** SQLite database integration stored at `%LOCALAPPDATA%\DriverMasterPro\driver-master.db`.
- **Native Desktop Interface:** WPF desktop UI with multilingual support (German default, Arabic/RTL, English, French, and Spanish).
- **Offline Architecture:** Works completely offline with no cloud account required.

### Diagnostic Limitations

Windows device properties do not always provide sufficient evidence to establish the physical identity, health, or operational condition of a device:

- `ConfigManagerErrorCode` alone is not sufficient to establish a complete root-cause diagnosis.
- `PNPDeviceID`, when available, provides an inventory key but does not independently prove physical device identity across scans.
- Diagnostic outputs explicitly distinguish confirmed Windows signals from unavailable or inconclusive (`Unknown`) states.

---

## 3. Safety & Scope

DriverMasterPro currently operates strictly as a **read-only** discovery and diagnostics tool.

The following operations are **outside** the current supported scope:

- Automatic driver installation or updates.
- Driver removal or disabling.
- Unverified system-level modifications.

> Planned or researched capabilities are never presented as implemented functionality. Any future driver-management features require separate engineering, cryptographic verification, and safety workflows before implementation.

---

## 4. Architecture & Technology Stack

| Area | Technology | Status |
| :--- | :--- | :--- |
| **Desktop Interface** | WPF (Windows Presentation Foundation) | Implemented |
| **Programming Language** | C# 14 | Implemented |
| **Framework** | .NET 10 (Windows Desktop Runtime) | Implemented |
| **Hardware Discovery** | Windows Management Instrumentation (WMI) | Implemented |
| **Local Persistence** | SQLite | Implemented |
| **Unit Testing** | .NET Test Infrastructure (Fake Inventory Provider) | Implemented |
| **Integration Testing** | Live WMI Hardware Tests | Available (Manual) |
| **AI Integration** | Local inference (framework TBD) | Research / Not Started |

---

## 5. Testing

DriverMasterPro separates hardware-independent automated unit testing from live WMI integration testing:

### Unit Tests (CI-Automated)
Unit tests use a controlled Fake Inventory Provider to validate scanner logic, database transactions, localization, and diagnostics without requiring physical hardware:

```powershell
dotnet test .\tests\DriverMasterPro.Tests\DriverMasterPro.Tests.csproj -c Release
```

### Integration Tests (Manual / Hardware-Dependent)
Integration tests exercise live Windows device discovery through WMI. This project is excluded from the main solution (`.sln`) and CI pipelines, and requires a Windows environment with real hardware:

```powershell
dotnet test .\tests\DriverMasterPro.IntegrationTests\DriverMasterPro.IntegrationTests.csproj -c Release
```

---

## 6. Getting Started

### Prerequisites
- Windows 10 or Windows 11 (x64)
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (10.0.100 or later)
- Visual Studio 2026 or Visual Studio Code *(optional)*

### Build & Run

```powershell
# Clone the repository
git clone https://github.com/grfzx0-star/DriverMasterPro.git
cd DriverMasterPro

# Restore and build in Release mode
dotnet restore
dotnet build .\DriverMasterPro.csproj -c Release

# Run the application
dotnet run --project .\DriverMasterPro.csproj -c Release
```

---

## 7. Development Roadmap

The roadmap represents engineering intentions, not guarantees of delivery. Features are marked as implemented only when supported by verifiable code and test evidence.

| Feature | Status |
| :--- | :--- |
| Core Application Foundation | Implemented |
| WMI Device Discovery | Implemented |
| Local SQLite Database & Scan History | Implemented |
| Multilingual UI & RTL Support | Implemented |
| Basic Error Code Diagnostics | Foundation |
| Automated Unit Testing | Implemented |
| Live WMI Integration Testing | Available |
| Advanced Diagnostics & Catalog Expansion | Planned |
| Local AI-Assisted Diagnostics | Research / Not Started |
| Verified Driver Management | Future Consideration |

---

## 8. Disclaimer

DriverMasterPro is an independent software development project. It is not affiliated with, endorsed by, or associated with Microsoft or any hardware manufacturer.

The application does not currently provide driver updates, automatic driver installation, or AI-powered diagnostics. Device information and diagnostic findings depend entirely on the data exposed by Windows and available hardware interfaces. Users remain responsible for decisions involving their operating system and hardware configuration.
| Feature | Status |
| :--- | :--- |
| Driver Download | Planned |
| Driver Installation | Planned |
| Driver Package Signature Verification | Planned |
| Driver Compatibility Validation | Planned |
| Driver Backup & Restore | Planned |
| Safe Driver Rollback | Planned |
## License

See the repository's `LICENSE` file for licensing terms.
