# flutter_launcher

Desktop Flutter app that guides the creation of a new Flutter project through a multi-step bootstrap flow.

The app collects the main project inputs:

- target folder
- project name
- app display name
- organization ID
- target platforms
- environments
- router shape

Then it runs the bootstrap pipeline and generates the destination project scaffold using `fvm flutter create`, dependency setup, architecture folders, templates, and validation steps.

## Prerequisites

- `fvm` installed and available in `PATH`
- Flutter desktop toolchains configured for the target platform
- a valid destination folder for the generated project

### Linux build setup

Ubuntu does not ship with all the toolchain needed to build a Flutter Linux desktop app. Install the system dependencies once:

```bash
sudo apt update
sudo apt install -y cmake ninja-build clang pkg-config libgtk-3-dev liblzma-dev
```

Then install the Flutter SDK version pinned by the project via FVM:

```bash
fvm install
fvm use
```

If `fvm install` asks for a GitHub username, you asked for a version that is not a published channel yet. Use a published channel instead:

```bash
fvm install stable
fvm use stable
```

#### Flutter version compatibility

The `pubspec.yaml` requires Dart `^3.11.4`. The `stable` channel that ships with older Flutter releases (e.g. 3.32.x → Dart 3.8.x) is too old. Pick a Flutter version whose bundled Dart satisfies the constraint:

```bash
fvm install 3.47.2
fvm use 3.47.2
```

#### VS Code Flutter SDK path

`.vscode/settings.json` already points `dart.flutterSdkPath` to `.fvm/flutter_sdk`, so the IDE picks up the version selected by `fvm use`. If VS Code still complains, reload the window (`Developer: Reload Window`).

#### Known issue: missing `native_assets` on Linux with Flutter 3.47.x

`flutter build linux --release` ends with a non-fatal CMake error on Flutter 3.47.x:

```
CMake Error at cmake_install.cmake:160 (file):
  file INSTALL cannot find ".../build/native_assets/linux":
  No such file or directory.
```

This project has no native assets, so the directory does not exist; the install step fails but the bundle is still produced. Workarounds, in order of preference:

1. Ignore the error — the bundle is at `build/linux/x64/release/bundle/flutter_launcher` and is fully functional.
2. Pin an older Flutter version where the issue does not reproduce:
   ```bash
   fvm install 3.32.5
   fvm use 3.32.5
   ```

#### Permissions error on first build

On a fresh checkout you may see `Permission denied` while CMake tries to copy the binary into `/usr/local/flutter_launcher`. That path is left over from a previous build cache. Clean and rebuild:

```bash
rm -rf build/
fvm flutter build linux --release
```

#### Verify the bundle

After a successful build, the executable is at:

```bash
build/linux/x64/release/bundle/flutter_launcher
```

Run it with:

```bash
./build/linux/x64/release/bundle/flutter_launcher
```

## Run

The launcher is a desktop GUI that drives the bootstrap pipeline. Run it through Flutter during development:

```bash
fvm flutter run -d macos
fvm flutter run -d linux
fvm flutter run -d windows
```

The app entrypoint is `lib/main.dart`. Replace `macos` with `linux` or `windows` when running on those platforms.

## Build

```bash
fvm flutter build macos --release
fvm flutter build linux --release
fvm flutter build windows --release
```

Desktop builds must be executed on the corresponding operating system:

- `macos` on macOS
- `linux` on Linux
- `windows` on Windows

After a successful build, the executable is at:

- macOS: `build/macos/Build/Products/Release/flutter_launcher.app`
- Linux: `build/linux/x64/release/bundle/flutter_launcher`
- Windows: `build/windows/x64/runner/Release/flutter_launcher.exe`

Run the Linux bundle directly with:

```bash
./build/linux/x64/release/bundle/flutter_launcher
```

## Usage

The launcher is interactive. Once the window opens:

1. Pick a **target folder** (an existing empty or placeholder-only directory where the new Flutter project will be scaffolded).
2. Fill in the **project inputs**:
   - project name (snake_case, used for the Dart package name and platform identifiers)
   - app display name (the user-visible label)
   - organization ID (reverse-DNS prefix for Android/iOS bundle IDs)
   - target platforms (`android`, `ios`, `web`, `macos`, `linux`, `windows`)
   - environments (one or more labels such as `dev`, `test`, `prod` — each becomes a separate entrypoint)
   - router shape (`root` or `shell`)
3. Start the bootstrap. A live log stream shows each step: preflight, FVM setup, `flutter create`, dependency installation, architecture scaffold, IDE config, validation.
4. When the pipeline finishes, the target folder contains a ready-to-build Flutter project. The generated structure includes:

   - `lib/entrypoints/<env>/main.dart` — one entrypoint per environment
   - `lib/app.dart` and `lib/main.dart` — shared app bootstrap
   - `lib/core/` — config, network, routing, theme, view models
   - `lib/features/{onboarding,home,profile}/` — feature modules with bindings, controllers, pages
   - `lib/l10n/` — localization files
   - `.vscode/launch.json` — one VS Code debug configuration per environment
   - `.idea/runConfigurations/flutter_<env>.xml` — one JetBrains run configuration per environment (only if `.idea/` exists)

## Build and run from VS Code

The repository ships VS Code configurations in `.vscode/`:

- `launch.json` — currently empty (`configurations: []`). Debug launch is handled by the task-based build flow instead.
- `tasks.json` — eight shell tasks wrapping the build and maintenance commands (`flutter pub get`, `build linux debug`, `build linux release`, `build macos debug`, `build macos release`, `build windows debug`, `build windows release`, `clean build`). Run a task from the palette with `Ctrl+Shift+P` → "Tasks: Run Task".
- `settings.json` — points `dart.flutterSdkPath` at `.fvm/flutter_sdk`, so the IDE uses the Flutter version pinned by `fvm use`.

The default build task (`Ctrl+Shift+B`) is `build linux release`. Switch it by editing `.vscode/tasks.json` and moving `isDefault: true` to another task entry.
