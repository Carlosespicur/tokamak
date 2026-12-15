# Building the library

To compile the library, CMake (3.25 or newer) should be installed in your system.

From the repository's root, run the following commands:

```sh
cd tokamak
cmake --preset <config-preset-name>
cmake --build --preset <build-preset-name>
```

Outputs files will be generated in `tokamak/build/<preset-name>/` folder.

Supported presets are listed below. See `tokamak/CMakePresets.json` file for more information:

## Configuration presets

| Preset | Platform |
| --- | --- |
| `linux-debug` | Linux |
| `linux-release` | Linux |
| `windows-msvc` | Windows, Visual Studio 2022 |

## Build presets

| Preset | Required configuration preset | Platform |
| --- | --- | --- |
| `linux-debug` | `linux-debug` | Linux |
| `linux-release` | `linux-release` | Linux |
| `windows-debug` | `windows-msvc` | Windows, Visual Studio 2022 |
| `windows-msvc` | `windows-msvc` | Windows, Visual Studio 2022 |
