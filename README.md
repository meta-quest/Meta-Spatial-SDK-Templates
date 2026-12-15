# Meta Spatial SDK Templates

This repository is a collection of code samples that demonstrate the capabilities of Meta Spatial SDK. [Meta Spatial SDK](https://developers.meta.com/vr/documentation/spatial-sdk/spatial-sdk-overview) is a new way to build immersive apps for Meta Horizon OS. Meta Spatial SDK lets you combine the rich ecosystem of Android development and the unique capabilities of Meta Quest via accessible APIs.

The samples in this repository are used for New Project Templates by the [Meta Horizon](https://plugins.jetbrains.com/plugin/26861-meta-horizon) Plugin for Android Studio. Each sample project includes source code, build scripts, and documentation to help developers understand how to use the SDK to build their own spatially-aware applications.

## Requirements

To try out these sample apps, you will need:

- A Meta Quest device (Quest 2/3/3S/Pro)
- Mac or Windows
  - [Android Studio Narwhal (2025.1.1) or newer](https://developer.android.com/studio) — required for Android Gradle Plugin 8.11
  - JDK 17 (bundled with Android Studio; needed separately only if you build from the command line)
  - [Meta Spatial Editor](https://developers.meta.com/vr/downloads/spatial-sdk/)

## Build tooling

These templates are configured for the build toolchain below. If you are upgrading
an existing project, match these versions:

| Tool                        | Version                        |
| --------------------------- | ------------------------------ |
| Gradle                      | 9.4.1 (via the Gradle wrapper) |
| Android Gradle Plugin (AGP) | 8.11.1                         |
| Kotlin                      | 2.1.0                          |
| JDK                         | 17                             |

> **Upgrading from an older template?** These templates use the Gradle 9.x wrapper
> with AGP 8.11.1. A project on AGP 8.5 (or earlier) running the Gradle 9.x
> wrapper can fail during native/CMake model sync, because that AGP version calls
> a Gradle API removed in Gradle 9 — upgrading AGP to 8.11.1 resolves it. If you
> are coming from Gradle 7/8, AGP 8.5 or earlier, or Kotlin 1.9, also review the
> [Gradle upgrade guide](https://docs.gradle.org/current/userguide/upgrading_major_version.html)
> and run the
> [AGP Upgrade Assistant](https://developer.android.com/build/agp-upgrade-assistant)
> in Android Studio, which automates most of the migration.

## Getting Started

First, ensure that all of the [requirements](#requirements) are met.

Then, to build and run a sample:

1. Add the [Meta Horizon Plugin for Android Studio](https://plugins.jetbrains.com/plugin/26861-meta-horizon) to your Android Studio IDE.
2. In the main toolbar, press "File" -> "New Spatial SDK Project" -> Fill out your project's information -> "Create"
3. Plug in your Quest device to your computer
4. Click the "Run" button in the Android Studio toolbar, the app will now be running on your headset

**Notes**:

- The templates require you to install [Meta Spatial Editor](https://developers.meta.com/vr/documentation/spatial-sdk/spatial-editor-overview).

## Templates

We currently have 1 template app:

- [StarterTemplate](/StarterTemplate) is a starter project that shows a basic 3D immersive scene with panels that communicate with each other.

## Documentation

The documentation for Meta Spatial SDK can be found [here](https://developers.meta.com/vr/develop/spatial-sdk).

## Release Notes

Find our official release notes [here](https://developers.meta.com/vr/release-notes/?search_key=spatial-sdk).

## Spatial SDK Gradle Plugin

The samples all include the Spatial SDK Gradle Plugin in their build files. This plugin is used for the [Spatial Editor integration](https://developers.meta.com/vr/documentation/spatial-sdk/spatial-sdk-editor#use-the-spatial-sdk-gradle-plugin) and for build-related features like [custom shaders](https://developers.meta.com/vr/documentation/spatial-sdk/spatial-sdk-custom-shaders).

Meta collects telemetry data from the Spatial SDK Gradle Plugin to help improve MPT Products. You can read the [Supplemental Meta Platforms Technologies Privacy Policy](https://www.meta.com/legal/privacy-policy/) to learn more.

## License

The Meta Spatial SDK Templates package is multi-licensed.

The majority of the project is licensed under the [Zero-Clause BSD License](https://opensource.org/license/0bsd), as found in the LICENSE file.

The [Meta Platform Technologies SDK license](https://developer.oculus.com/licenses/oculussdk/) applies to the Meta Spatial SDK and supporting material, and to the assets used in the Meta Spatial SDK Templates package. The [MPT SDK license](https://github.com/meta-quest/Meta-Spatial-SDK-Templates/tree/main/StarterTemplate/app/src/main/assets/LICENSE.md) can be found in the asset folder of each sample.

Specifically, all the supporting materials in each template's `app/src/main/assets` folders including 3D models, videos, sounds, and others, are licensed under the [MPT SDK license](https://developer.oculus.com/licenses/oculussdk/).

## Meta VR AI tooling

This repo is wired up for Meta VR AI tooling: `AGENTS.md`, `.vscode/extensions.json`, `.mcp.json`, `.cursor/rules/`, and a few client-specific dotfiles surface the **Meta VR extension** for VS Code/Cursor, the `metavr` MCP server, and the Meta VR skill set automatically.

Full toolchain, including Meta Spatial SDK skills and per-client install instructions: [github.com/meta-quest/agentic-tools](https://github.com/meta-quest/agentic-tools).

With Node.js installed, run the current CLI and configure your AI agent:

```sh
npx -y metavr@latest init
```

Or install the native Meta VR CLI from the public installer:

macOS / Linux:

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Windows PowerShell:

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js. The checked-in project MCP configurations `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, `opencode.jsonc` still launch `npx -y metavr@latest`, so those entries require Node.js. `metavr init` sets up global agent configuration; it does not rewrite these project files.

For a local native override, keep the existing `metavr` entry and other client-specific fields (such as `type`, `enabled`, and `env`, if present). In `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, set `command` to `"metavr"` and `args` to `["mcp", "server"]`. In `opencode.jsonc`, set the entry's `command` array to `["metavr", "mcp", "server"]`. Use the executable on `PATH`, not an absolute host path. Keep the override local; the repository defaults remain `npx -y metavr@latest`.
