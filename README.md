# Hi there, I'm grfzx0-star 👋

[![GitHub Repo](https://img.shields.io/badge/github-repo-blue?logo=github)](https://github.com/grfzx0-star/grfzx0-star)

Windows Desktop & Local-First AI Developer focused on deterministic diagnostics, clean architecture (C# / .NET 10 / WPF), and offline-first utilities.

> **DE:** Entwickler für Windows-Desktop-Anwendungen (C# / .NET 10 / WPF) und lokale KI-Werkzeuge mit Fokus auf deterministische Systemdiagnose und Offline-First-Architektur.

<div dir="rtl" align="right">

**AR:** مطوّر تطبيقات سطح المكتب لنظام Windows (C# / .NET 10 / WPF) وأدوات الذكاء الاصطناعي المحلية، مع التركيز على التشخيص الدقيق للأنظمة والعمل دون اتصال بالإنترنت (Offline-First).

</div>

---

### 🚀 Featured Open-Source Project

#### [DriverMasterPro](https://github.com/grfzx0-star/DriverMasterPro)

A lightweight, **read-only** Windows hardware inventory and diagnostic utility built with **C#**, **.NET 10**, and **WPF (MVVM)**.

* **Implemented Capabilities (`v0.2`):**
  * **Hardware & Driver Inventory:** Non-destructive device enumeration via WMI abstraction.
  * **Scan History Persistence:** Local storage and session tracking powered by SQLite (`Microsoft.Data.Sqlite`).
  * **Rule-Based Diagnostics:** Automated detection of device status codes and configuration anomalies without modifying system files.
  * **Architecture & Quality:** Separation of UI and ViewModels, backed by automated Unit and Integration tests in GitHub Actions CI *(Note: Live hardware WMI queries are excluded from cloud CI runners)*.
* **Planned Roadmap (Not Yet Implemented):**
  * Driver package backup and export.
  * Controlled driver installation and rollback workflows.

---

### 🛠️ Tech Stack & Engineering Principles

| Domain | Technologies & Standards |
| :--- | :--- |
| **Desktop & Core** | C#, .NET 10, WPF, MVVM, WMI, PowerShell |
| **Data & Persistence** | SQLite (`Microsoft.Data.Sqlite`), LocalStorage / IndexedDB |
| **AI & Local Tooling** | Python 3.15, Pydantic AI, Local OCR / VLM Workflows |
| **Quality & DevOps** | xUnit, GitHub Actions CI, Deterministic & Read-Only Audits |

* **Core Philosophy:** *Finish First, Optimize Later.* Every feature must be backed by verifiable build artifacts and passing CI checks before expanding scope.

---

### 🔒 Private & Active Workspaces
* **COLORText AI:** Offline-first Windows 11 screenshot-to-rich-text utility *(In active development)*.
* **05_Pydantic_AI:** Local structured AI agent experiments and governance workflows.
* **UAS-Android:** Mobile utility project.
