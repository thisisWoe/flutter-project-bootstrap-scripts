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

`flutter_launcher/.vscode/settings.json` already points `dart.flutterSdkPath` to `.fvm/flutter_sdk`, so the IDE picks up the version selected by `fvm use`. If VS Code still complains, reload the window (`Developer: Reload Window`).

#### Known issue: `prod` target on Linux with Flutter 3.47.x

`flutter build linux --target=lib/entrypoints/prod/main.dart --release` fails on Flutter 3.47.x with:

```
CMake Error at cmake_install.cmake:160 (file):
  file INSTALL cannot find ".../build/native_assets/linux":
  No such file or directory.
```

The generated `prod` entrypoint does not produce native assets on Linux, so CMake cannot copy a missing directory. Workarounds, in order of preference:

1. Use the `dev` entrypoint for Linux builds:
   ```bash
   fvm flutter build linux --target=lib/entrypoints/dev/main.dart --release
   ```
2. Pin an older Flutter version where the issue does not reproduce:
   ```bash
   fvm install 3.32.5
   fvm use 3.32.5
   ```
3. Patch `prod/main.dart` so it depends on a package that produces native assets, then rebuild.

#### Permissions error on first build

On a fresh checkout you may see `Permission denied` while CMake tries to copy the binary into `/usr/local/flutter_launcher`. That path is left over from a previous build cache. Clean and rebuild:

```bash
rm -rf build/
fvm flutter build linux --target=lib/entrypoints/dev/main.dart --release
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

Development entrypoint:

```bash
fvm flutter run -d macos -t lib/entrypoints/dev/main.dart
```

Production-like entrypoint:

```bash
fvm flutter run -d macos -t lib/entrypoints/prod/main.dart
```

Replace `macos` with `linux` or `windows` when running on those platforms.

## Build

Prod build commands:

```bash
fvm flutter build macos -t lib/entrypoints/prod/main.dart
fvm flutter build linux -t lib/entrypoints/prod/main.dart
fvm flutter build windows -t lib/entrypoints/prod/main.dart
```

Dev build commands:

```bash
fvm flutter build macos -t lib/entrypoints/dev/main.dart
fvm flutter build linux -t lib/entrypoints/dev/main.dart
fvm flutter build windows -t lib/entrypoints/dev/main.dart
```

Desktop builds must be executed on the corresponding operating system:

- `macos` on macOS
- `linux` on Linux
- `windows` on Windows

## Build and run from VS Code

The repository ships VS Code configurations in `.vscode/`:

- `launch.json` — six debug configurations (dev/prod × macos/linux/windows). Open the Run and Debug panel and pick one to start the app with breakpoints.
- `tasks.json` — eight shell tasks wrapping the build commands above (`build linux prod`, `build macos dev`, etc.). Run a task from the palette with `Ctrl+Shift+P` → "Tasks: Run Task".
- `settings.json` — points `dart.flutterSdkPath` at `.fvm/flutter_sdk`, so the IDE uses the Flutter version pinned by `fvm use`.

The default build task (`Ctrl+Shift+B`) is `build linux prod`. Switch it by editing `.vscode/tasks.json` and moving `isDefault: true` to another task entry.
