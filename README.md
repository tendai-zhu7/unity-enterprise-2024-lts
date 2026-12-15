<h1 align="center">Unity Enterprise 2024 Lts - Collaborative Game Engine for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-f59e0b?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Unity Enterprise 2024 Lts - game engine, cross-platform builds, enterprise licensing, Windows editor</i></p>

<p align="center"><img src="./assets/cover.png" alt="Unity Enterprise 2024 Lts on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://tendai-zhu7.github.io/unity-enterprise-2024-lts/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added Version Control integration for Asset Database changes so Perforce and Plastic SCM checkouts now appear in the Editor Changes panel.
* Improved incremental build times when generating UWP, Xbox, and PlayStation player packages from the same project.
* Fixed crash in the Package Manager when resolving embedded packages after switching platforms to Windows Standalone.
* Added a Batch Mode option to the build pipeline that skips asset reimports when only shader variants change.
* Removed the legacy Occlusion Culling window and replaced it with the Occlusion Culling overlay under the Scene view.

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 2024.3.1f1 | 2026-02-18 | Version Control panel, faster UWP and console builds, occlusion overlay |
| 2024.2.4f1 | 2026-01-27 | Package Manager fixes, shader variant stripping, Build Automation API |
| 2024.2.2f1 | 2026-01-08 | Addressables profile import fix, Timeline performance, license heartbeat |
| 2024.1.6f1 | 2025-12-16 | IL2CPP codegen improvements, split assembly loading, Hub sync fix |
| 2024.1.3f1 | 2025-11-20 | Collaborator for Projects fixes, editor startup time, minor UI changes |

## Core features

* Builds and publishes 2D and 3D player packages to Windows, macOS, Android, iOS, and supported consoles from one project.
* Includes the Enterprise license server client for floating seat allocation across build farm machines.
* Ships Unity Version Control and Perforce integrations for scene, prefab, and asset locking.
* Provides Addressables and AssetBundle pipelines with content catalogs, remote content updates, and variant stripping.
* Covers the Editor, Hub, and Unity Test Framework for Play Mode and Edit Mode automated testing.
* Includes IL2CPP, Burst, and Jobs for ahead-of-time compilation and multithreaded runtime code.
* Supports URP and HDRP render pipelines with cross-platform shader variant collection in Build Settings.
* Offers Build Automation and cloud build targets with signed artifact export for release pipelines.
​
## Migration from previous versions

Projects created in 2023 LTS open in 2024 LTS after a one time upgrade prompt that reimports the Library folder and converts serialized prefab and scene data to the 2024 schema. The legacy occlusion settings in Tag Manager are dropped in favor of the new Occlusion Culling overlay, and custom build scripts that call the old Package Manager batch APIs must be updated to the 2024 method signatures. The Hub no longer installs 2023 editor components alongside 2024 components in the same installation folder.

Before upgrading, back up your project folder and your `Library`, `ProjectSettings`, and `Packages` directories, or commit the working tree to Version Control. Export any custom Addressables profiles through `Window > Asset Management > Addressables > Profiles` and copy the resulting config files to a location outside the project. Install the 2024 LTS editor through the Hub, reopen the project on a branch, and let the asset import complete before running a full player build.

## FAQ

### Can I run 2023 LTS and 2024 LTS editors side by side on one machine?
Yes. The Hub keeps 2024 LTS in its own installation directory and does not overwrite 2023 LTS editors. Keep each project's Library folder separate and avoid opening the same project with both editors at the same time.

### How does Enterprise seat licensing work with Build Automation?
Build Automation agents request a floating seat from the license server at job start and release it when the job finishes. Ensure the agent machines can reach the license server port and that the seat pool has capacity for the number of concurrent build jobs you schedule.

### Which render pipelines can I use for console and desktop targets in 2024 LTS?
URP 17 and HDRP 17 ship with 2024 LTS and both support Windows, macOS, and the console targets in the install list. Built-in Render Pipeline remains available for existing projects and is still selectable in the Graphics settings.

### Are custom packages and DLLs from 2023 LTS compatible after upgrading?
Most managed plugins and custom packages work unchanged provided they target the 2024 API. Rebuild any native plugin DLLs against the 2024 headers and re-export Addressables content after the upgrade completes because catalog hashes change with the new schema.
​
## Notes

Unity, the Unity logo, and Unity Enterprise are trademarks of Unity Technologies. Version numbers, dates, and build highlights above describe the 2024 LTS channel and may differ from the release notes published on the Unity download archive.

<!-- m:07c7481af0 -->
