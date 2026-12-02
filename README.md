<h1 align="center">Solidworks CAD - Parametric 3D Design Suite on Windows 10/11</h1>

<p align="center"><i>Solidworks CAD is a parametric 3D modeling environment built around sketch-driven part design, assembly mating, and drawing generation. The Windows build connects to a local or networked license server and stores user settings under the standard AppData profile paths.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-44cc11?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Solidworks CAD on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://chetanlopez3.github.io/solidworks-cad-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Solidworks CAD is a computer-aided design application for mechanical engineers and product design teams. On Windows it installs as a desktop x64 application that runs its own geometry kernel, manages a local feature tree per document, and writes native part, assembly, and drawing files to disk. The installer registers file associations and a license client service that starts with the operating system.

The build integrates with the Windows shell through file type registration, a background licensing service, and per-user configuration directories. The application decides its own memory and GPU allocation, while the user chooses the license server address, the working directory for templates and Toolbox content, and whether PDM vault access is enabled. Network file access goes through mapped drives or UNC paths that the user configures.

## Capabilities

* Runs as an x64 desktop process that registers .SLDPRT, .SLDASM, and .SLDDRW file associations in Windows Explorer.
* Starts the Solidworks Licensing Service as a background service that reads its server list from a configured license file.
* Reads and writes user preferences to the per-user AppData directory so settings survive upgrades.
* Exposes a COM automation interface (SldWorks.Application) that lets scripts open documents, rebuild models, and export files.
* Provides a Task Scheduler entry for batch operations such as drawing export and file conversion.
* Maps the FeatureManager tree and PropertyManager panels to dockable windows that persist their layout per user.
* Supports GPU-accelerated RealView and draft-quality display modes through the installed graphics driver.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2) |
| CPU | 4-core x64, 2.5 GHz | 8-core x64, 3.5 GHz or higher |
| RAM | 16 GB | 32 GB or more for large assemblies |
| GPU | DirectX 11, 2 GB VRAM, certified driver | DirectX 12, 4 GB VRAM, certified driver |
| Storage | 20 GB free on SSD | 50 GB free NVMe SSD |
| License | Local or network license server reachable | Redundant license server with PDM vault |

## Edition Comparison

| Edition | License model | Included add-ins | Concurrent seats | Best for |
|---|---|---|---|---|
| Standard | Per-seat, node-locked or network | Part, assembly, drawing | 1 per license | Single designers and small shops |
| Professional | Per-seat, network | Standard plus Toolbox, PhotoView 360, eDrawings Pro | 1 per license | Teams needing standard parts libraries |
| Premium | Per-seat, network | Professional plus Simulation, Routing, TolAnalyst | 1 per license | Groups doing structural and pipe routing work |
| Education | Per-seat, term | Premium feature set with watermark | 1 per license | Classroom and student coursework |

Pick Standard when only part and drawing work is needed, and move to Professional or Premium once shared Toolbox libraries, rendering, or simulation enter the workflow.

## Configuration Reference

Configuration lives under the standard per-user and machine-wide Windows profile paths.

| Path | Purpose |
|---|---|
| `%APPDATA%\SolidWorks` | Per-user preferences, toolbar layouts, and hotkey assignments |
| `%LOCALAPPDATA%\SolidWorks` | Local cache, recent document list, and thumbnail store |
| `%PROGRAMDATA%\SolidWorks` | Shared license client settings and Toolbox database location |
| `%PROGRAMDATA%\SolidWorks\Toolbox` | Standard parts library and hole wizard data |
| `%LOCALAPPDATA%\SolidWorks\Logs` | Session logs and crash dumps for diagnostics |

## Everyday Usage

* Launch Solidworks and pick a template from the New Document dialog to start a part, assembly, or drawing.
* Open the Tools menu, then Options, to set the license server address and default template folders.
* Use Insert, Components, Existing Part to place a part into an assembly and apply mates from the Mate tool.
* Run File, Save As and select eDrawings or STEP to export a model for review or downstream tools.

## FAQ

### Can I run Solidworks CAD without a network license server?

Yes. The installer supports a standalone node-locked activation that stores its license locally, and the license mode is chosen during installation rather than at runtime.

### Does the Windows build support PDM vault connections?

The Professional and Premium editions include PDM client components. Vault server addresses are entered in the PDM login dialog and stored per user, while the vault itself runs on a separate server.

### Where does Solidworks store its Toolbox standard parts?

The Toolbox database and part files sit under `%PROGRAMDATA%\SolidWorks\Toolbox` by default. The location can be changed in Options, and a shared network path is common on multi-seat installs.

### Can I automate drawing exports from the command line?

The Task Scheduler utility accepts a batch file of document paths and export formats, and the COM interface allows scripts to open, rebuild, and save documents without manual interaction.

## Notes

Solidworks is a trademark of Dassault Systemes SolidWorks Corporation. This page describes the Windows client behavior and paths only, and is not affiliated with or endorsed by the vendor.