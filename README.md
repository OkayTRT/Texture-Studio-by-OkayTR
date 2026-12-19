# Texture Studio

**Texture Studio** is a client-side Resource Pack editor for Minecraft Java Edition. It lets you browse packs, create editable working copies, inspect textures, and edit PNG artwork without leaving the game.

> **Development status:** Texture Studio is still in development. Features and compatibility may change between releases. Back up important Resource Packs before editing them.

## Compatibility

| Component | Supported target |
|---|---|
| Minecraft Java Edition | 26.2 |
| Fabric Loader | 0.19.5 or newer |
| Fabric API | 0.161.2+26.2 or newer for Minecraft 26.2 |
| Java | 25 or newer |
| Mod environment | Client only |
| Mod version | 1.0.3 |

This source tree is configured specifically for **Minecraft 26.2 and Fabric Loader 0.19.5**. It is not a multi-version build.

## Features

### Resource Pack management

- Browse Resource Packs stored in Minecraft's `resourcepacks` directory.
- Inspect folder-based packs and ZIP archives.
- Create a separate editable working copy from a source pack.
- View pack information and edit the name, description, and `pack.png` of an eligible working copy.
- Search and filter texture entries by name, path, namespace, and category.
- View texture dimensions, file size, and animation metadata when available.
- Browse recently edited textures.

### Pixel editor

- Pencil, eraser, eyedropper, and contiguous bucket-fill tools.
- Adjustable grid step, with drawing and erasing aligned to whole grid cells.
- Colour browser with HEX input and recently used colours.
- Zoom, canvas panning, and fit-to-view.
- Undo and redo history.
- Save edits to an eligible working copy.
- Persistent editing-session recovery.

### Import and replace PNG textures

- Import a new PNG into a working copy. When a texture is selected, the new file is placed alongside it; otherwise, the default destination is `assets/minecraft/textures/item`.
- Replace a selected PNG while preserving its Resource Pack path.
- Replace a texture in an active working copy: Texture Studio temporarily disables that working copy, writes the replacement, restores its original position in the enabled-pack list, and reloads Minecraft resources.
- Validate PNG file content and image dimensions before writing.

### Languages

- English (`en_us`)
- French (`fr_fr`)

## Current limitations

- **Animated textures are detected but are read-only.** Editing animation frames and `.mcmeta` animation settings is not available in this release.
- Writing is limited to verified Texture Studio working copies stored as directories. Original packs and ZIP archives are not edited directly.
- Importing a new texture is limited to inactive working copies. Replacing an existing texture is also supported on an active working copy.
- The native PNG file picker uses Windows Forms through PowerShell and is currently available on Windows only. Other operating systems may not support PNG selection through that dialog.
- Compatibility with third-party client mods and graphics mods should be tested on the user's actual mod setup.

## Installation

1. Install Minecraft Java Edition 26.2.
2. Install Fabric Loader 0.19.5 or newer for Minecraft 26.2.
3. Install the matching Fabric API release.
4. Build Texture Studio using the instructions below, or download a compatible release JAR published.
5. Place `texture-studio-1.0.3-mc26.2-fabric0.19.5.jar` in your Minecraft `mods` directory.
6. Launch the Fabric profile.

Texture Studio is a client-side mod; it does not need to be installed on a dedicated server.

## Build from source

### Requirements

- JDK 25 or newer (a full JDK, including `javac`).
- Internet access for the initial Gradle distribution and dependency downloads.
- Windows users can use the included `build-mod.bat` script.

### Windows

1. Clone or download this repository.
2. Open the project directory.
3. Run `build-mod.bat`.
4. When the build succeeds, find the mod JAR in `build/libs/`.

The script checks that a compatible JDK is available, runs `clean build`, and verifies that the expected JAR was produced.

### Command line

```bash
./gradlew clean build
```

On Windows, the equivalent command is:

```powershell
.\gradlew.bat clean build
```

The included Gradle bootstrap scripts download the pinned Gradle 9.8.2 distribution and verify its SHA-256 checksum. Minecraft and Fabric dependencies are resolved by Gradle during the build.

## In-game controls

| Input | Action |
|---|---|
| `F6` | Open Texture Studio |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` or `Ctrl + Shift + Z` | Redo |
| `Ctrl + S` | Save the current texture |
| Left mouse button + drag | Draw or erase across grid cells |
| Middle mouse button + drag | Pan the canvas |
| Mouse wheel over the canvas | Zoom toward the pointer |

The open-studio key can be changed through Minecraft's Controls menu.

## Safety and file handling

- Creating a working copy does not modify the source pack.
- The mod checks that write targets are recognized working copies inside the Resource Packs directory.
- ZIP archives, original packs, symbolic-link paths, and unsupported targets are not writable through the texture import/replacement workflow.
- When replacing a texture in an active working copy, the mod temporarily changes the enabled-pack selection and restores it after the write operation.
- Imported image files are copied; the selected source file on disk is not moved or deleted.
- Keep independent backups of important packs. Filesystem failures, game crashes, or third-party pack tools can still cause unexpected results.

## External interactions and privacy

Texture Studio primarily works with the local Minecraft client and local files. At runtime, it does not require an account, a remote service, or a backend server. It does not include telemetry or analytics collection.

The build process accesses the network to download the pinned Gradle distribution and the Minecraft/Fabric build dependencies. The colour browser can open an external colour-reference website when the user explicitly selects that link. The Windows PNG picker launches a local PowerShell/Windows Forms dialog; selected files are processed locally.

## Reporting issues

When opening a GitHub issue, include:

- Texture Studio version.
- Minecraft version, Fabric Loader version, and Fabric API version.
- Java version.
- Steps to reproduce the problem.
- Relevant lines from the Minecraft log or crash report.

Remove personal information, account details, and private filesystem paths from logs before posting them.

## License

Texture Studio is distributed under the MIT License. See [LICENSE](LICENSE) for the full text.
