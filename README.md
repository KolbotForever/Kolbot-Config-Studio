# Kolbot Config Studio

Kolbot Config Studio is a visual editor for **Blizzhackers Kolbot character config files**. It is built to let non-code users create, edit, and validate Kolbot configs without needing to understand JavaScript, raw config arrays, or internal Kolbot IDs.

The editor keeps the real Kolbot config structure, but replaces many hard-to-read fields with plain-language labels, selectors, buttons, pickers, safety checks, and guided explanations.

## What It Does

- Opens and saves real Kolbot character config files.
- Shows settings in the same top-to-bottom order as the original config.
- Replaces `true` / `false` with clearer `Yes` / `No` style controls.
- Converts many typed fields into named selectors, pickers, grids, or guided builders.
- Preserves unsupported custom code and comments instead of blindly overwriting them.
- Detects real character names and saved D2Bot profile data for safer team setups.
- Includes a **Team Check** feature to help catch leader/leecher mistakes.
- Includes a built-in **Update Center** for GitHub Releases.

## Main Features

- Diablo II inspired theme with themed help popups and shared app icon.
- Simple mode and advanced mode.
- Inline help buttons for settings that usually confuse people.
- Selector-based editing for many fields that normally require code or raw numbers.
- Safer array editing for names, messages, filters, and grouped values.
- Inventory grid editor instead of raw `0` / `1` lines.
- Validation warnings before bad config saves.
- Review-changes mode, search, jump-to-warning, and jump-to-edit tools.

## Quick Start

1. Launch the editor with [run_kolbot_config_studio.bat](/C:/Users/DarcAntec/Desktop/Kolbot%20Character%20Config%20Editor/run_kolbot_config_studio.bat).
2. Click **Set Kolbot Folder** and choose your Kolbot install.
3. Open an existing character config or create a new one from the class template.
4. Edit settings visually.
5. Save the config back to Kolbot.

## Important Behavior

- The editor works with **real Kolbot config files**, not a separate custom format.
- Many fields now use safer UI controls, but the save output is still valid Kolbot JavaScript.
- If the editor sees advanced custom code it does not understand safely, it preserves that code instead of trying to rewrite it.
- Team-name fields prefer **character names**, not profile names, unless a field explicitly expects profiles.
- Inventory protection matters. If inventory rows are set incorrectly, the bot can move or lose items.

## Team Setup Help

Leader and leecher setups are one of the most common failure points in Kolbot. Kolbot Config Studio helps by:

- detecting scanned character names from configs and saved D2Bot data
- warning when a leader field looks like a profile name instead of a character name
- checking common relationship mistakes for followers, rushers, rushees, MF helpers, Battle Orders setups, and quit lists
- offering quick actions where possible instead of forcing manual correction

Use the **Team Check** button after setting up multiple team configs.

## Update System

Kolbot Config Studio has a built-in update center connected to:

- [KolbotForever/Kolbot-Config-Studio](https://github.com/KolbotForever/Kolbot-Config-Studio)

The updater checks GitHub Releases, reads release notes, downloads the newest installer asset, and launches it.

## Files In This Folder

- [kolbot_character_editor.py](/C:/Users/DarcAntec/Desktop/Kolbot%20Character%20Config%20Editor/kolbot_character_editor.py)
  Main application UI.
- [kolbot_config_runtime.py](/C:/Users/DarcAntec/Desktop/Kolbot%20Character%20Config%20Editor/kolbot_config_runtime.py)
  Parser and config-save logic.
- [kolbot_project_runtime.py](/C:/Users/DarcAntec/Desktop/Kolbot%20Character%20Config%20Editor/kolbot_project_runtime.py)
  Kolbot project scanning, config discovery, and profile/name detection.
- [kolbot_update_runtime.py](/C:/Users/DarcAntec/Desktop/Kolbot%20Character%20Config%20Editor/kolbot_update_runtime.py)
  GitHub release and updater runtime.
- [kolbot_release_metadata.py](/C:/Users/DarcAntec/Desktop/Kolbot%20Character%20Config%20Editor/kolbot_release_metadata.py)
  App version, slug, and default GitHub repo.
- [run_kolbot_config_studio.bat](/C:/Users/DarcAntec/Desktop/Kolbot%20Character%20Config%20Editor/run_kolbot_config_studio.bat)
  Launches the app from source with Python.
- [build_kolbot_config_studio.bat](/C:/Users/DarcAntec/Desktop/Kolbot%20Character%20Config%20Editor/build_kolbot_config_studio.bat)
  Builds the packaged app folder with PyInstaller.
- [build_kolbot_config_studio_installer.bat](/C:/Users/DarcAntec/Desktop/Kolbot%20Character%20Config%20Editor/build_kolbot_config_studio_installer.bat)
  Builds the installer with Inno Setup.
- [KolbotConfigStudio.iss](/C:/Users/DarcAntec/Desktop/Kolbot%20Character%20Config%20Editor/KolbotConfigStudio.iss)
  Installer definition.

## Building The App

To build the packaged app folder:

- run [build_kolbot_config_studio.bat](/C:/Users/DarcAntec/Desktop/Kolbot%20Character%20Config%20Editor/build_kolbot_config_studio.bat)

To build the installer:

- run [build_kolbot_config_studio_installer.bat](/C:/Users/DarcAntec/Desktop/Kolbot%20Character%20Config%20Editor/build_kolbot_config_studio_installer.bat)

Requirements for source/build work:

- Windows
- Python 3.12
- Inno Setup 6 for installer builds

## Current Version

- Version: `V0.1.0`
- Build date: `2026-03-28`

## Goal

The goal of this project is simple:

Make Kolbot character configuration understandable, safer, and faster for normal users without breaking compatibility with real Kolbot config files.
