# Texture Studio

**Texture Studio** is a client-side mod for Minecraft Java Edition that lets players browse, inspect, import, replace, and edit Resource Pack textures without leaving the game.

> **Development status:** Texture Studio is still in development. Features, compatibility, and stability may change between releases. Back up important Resource Packs before editing them.

## Features

### Resource Pack explorer

- Browse folder-based Resource Packs and inspect ZIP archives.
- Create separate editable working copies from source packs.
- View pack information and manage the name, description, and `pack.png` of eligible working copies.
- Search and filter textures by name, path, namespace, and category.
- View texture thumbnails, dimensions, file sizes, and available animation metadata.
- Browse recently edited textures for each Resource Pack.

### Pixel-art editor

- Pencil, eraser, eyedropper, and contiguous bucket-fill tools.
- Adjustable grid step: 1, 2, 4, 8, 16, 32, or 64 source pixels.
- The pencil paints an entire grid cell; the eraser clears an entire grid cell.
- Zoom, canvas panning, and fit-to-view controls.
- Undo and redo history.
- Colour browser with base colours, an extended HSV palette, HEX input, and recently used colours.
- Persistent editing-session recovery.
- Full-resolution PNG editing with background image-processing tasks.

### Import and replace textures

- Import a PNG into a working copy. When a texture is selected, the new file is placed alongside it; otherwise, the default destination is `assets/minecraft/textures/item`.
- Replace a selected PNG while preserving its Resource Pack path.
- Replace a texture in an active working copy. Texture Studio temporarily disables that working copy, writes the replacement, restores its previous position in the enabled-pack list, and reloads Minecraft resources.
- Validate PNG file content and image dimensions before writing.
- Imported source files are copied; they are not moved or deleted.

### Resource Pack information and icon

- Edit the name and description of eligible working copies.
- Import a Resource Pack icon as `pack.png` using the file selector.
- Validate the icon as a square PNG before replacing the existing pack icon.

### Languages

- English (`en_us`)
- French (`fr_fr`)

## Compatibility

Texture Studio is a **client-side Fabric mod**. Use the build that matches both your Minecraft version and Fabric Loader version.

| Minecraft Java | Fabric Loader | Fabric API | Texture Studio |
|---|---:|---|---:|
| 26.2 | 0.19.3 | `0.161.2+26.2` | 1.0.3 |
| 26.2 | 0.19.5 | `0.161.2+26.2` | 1.0.3 |
| 26.2 | 0.20.1 | `0.161.2+26.2` | 1.0.3 |
| 26.3 | 0.20.1 | `0.169.4+26.3` | 1.0.3 |

### Build toolchain

| Component | Version |
|---|---:|
| Java / JDK | 25 or newer |
| Fabric Loom | 1.19.7 |
| Gradle | 9.8.2 |

Each compatibility target has its own matching Gradle configuration. Do not mix the Minecraft, Fabric Loader, or Fabric API versions from different rows. The primary source configuration in this repository targets **Minecraft 26.2 / Fabric Loader 0.19.5**; use the corresponding source package or release configuration for the other targets.

**Testing note:** The compatibility configurations are provided for the targets listed above. A successful static check or standalone test does not replace a full Gradle build and an in-game test on the exact Minecraft, Loader, and Fabric API combination. Check the release notes for the validation status of each build.

## Installation

1. Install Minecraft Java Edition for one of the supported versions above.
2. Install the matching Fabric Loader version.
3. Install the matching Fabric API version.
4. Download or build the matching Texture Studio JAR.
5. Place the JAR in the Minecraft `mods` directory for that Fabric profile.
6. Launch Minecraft using the matching Fabric profile.

Texture Studio runs on the client. It does not need to be installed on a dedicated server.

## Build from source

### Requirements

- JDK 25 or newer (a full JDK including `javac`).
- Internet access for the initial Gradle distribution and dependency downloads.
- The matching source configuration for the Minecraft and Fabric Loader target you want to build.

### Windows

1. Clone or download the repository.
2. Open the project directory for the desired compatibility target.
3. Run `build-mod.bat`.
4. When the build succeeds, find the generated JAR in `build/libs/`.

The build script checks that a compatible JDK is available, runs the Gradle build, and checks that the expected JAR was produced.

### Command line

On Windows:

```powershell
.\gradlew.bat clean build
```

On Linux or macOS, if the selected build configuration supports your environment:

```bash
./gradlew clean build
```

The Gradle bootstrap uses the pinned Gradle distribution and verifies its checksum before using it. Minecraft and Fabric dependencies are resolved by Gradle during the build.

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

## File safety and working copies

Texture Studio is designed to avoid writing directly to original Resource Packs.

- Create a Texture Studio working copy before editing a pack.
- Write operations are limited to eligible working copies stored as directories.
- Original source packs and ZIP archives are not edited directly.
- Importing a new texture is limited to an inactive working copy.
- Replacing an existing texture is also supported on an active working copy. The mod temporarily removes the working copy from the enabled-pack selection, performs the write, restores the previous selection order, and reloads resources.
- PNG files are validated before they are written. The selected source image is copied; it is not moved or deleted.
- Texture PNG limits: 64 MB maximum file size, 8,192 pixels maximum on either side, and 16,777,216 pixels maximum total.
- Resource Pack icon (`pack.png`) limits: square image, up to 1,024 × 1,024 pixels and 4 MB.
- Animated textures are not writable through the current PNG replacement workflow because their animation metadata must be preserved.

Keep independent backups of important packs. Filesystem failures, game crashes, or third-party pack tools can still cause unexpected results.

## Current limitations

- **Animated textures are detected and previewed, but are read-only.** Editing animation frames and `.mcmeta` animation settings is not available in this release.
- ZIP Resource Packs and original packs are read-only; create a working copy to edit their contents.
- Importing a new texture is restricted to inactive working copies. Replacing an existing texture can be done in an active working copy.
- The native PNG file selector uses Windows Forms through PowerShell and is currently available on Windows only.
- Compatibility with third-party client, rendering, and graphics mods (including Sodium, Iris, and other client modifications) should be tested on the exact mod setup. Compatibility is not guaranteed solely by the Fabric target.

## External interactions and privacy

Texture Studio primarily interacts with the local Minecraft client and the local file system.

- At runtime, it does not require an account, remote service, backend server, or telemetry endpoint.
- It does not include telemetry or analytics collection.
- The Windows PNG selector launches a local PowerShell / Windows Forms process. Selected files are processed locally.
- The colour browser can open an external colour-reference website when the user explicitly selects that link.
- Building the mod requires network access to download the pinned Gradle distribution and Minecraft / Fabric build dependencies.

## Reporting issues

When opening an issue, include:

- Texture Studio version.
- Minecraft version, Fabric Loader version, and Fabric API version.
- Java version.
- Operating system.
- Steps to reproduce the problem.
- Relevant lines from the Minecraft log or crash report.

Remove personal information, account details, access tokens, and private filesystem paths from logs before posting them.

## Contributing

Contributions and bug reports are welcome. Before opening a pull request:

1. Explain the problem or improvement.
2. Keep changes focused and compatible with the intended Minecraft / Fabric target.
3. Run the relevant tests and a full `clean build` on JDK 25.
4. Include manual test steps and update this README when user-visible behaviour changes.

## License

Texture Studio is distributed under the MIT License. See [LICENSE](LICENSE) for the full text.
