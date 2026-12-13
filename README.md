# Tokamak Physics Engine fork

This is an **unofficial fork** of [Tokamak Physics Engine](https://sourceforge.net/projects/tokamakp/),
a real-time rigid body physics library for games, originally written by David Lam.

The purpose of this fork is **learning**: studying how a physics engine works and
experimenting with its code. It is not affiliated with or endorsed by the
original authors.

> [!NOTE]
> This repository contains altered versions of the original software. Changes
> made in this fork are recorded in the [changelog](CHANGELOG.md).

## Original code

The [`legacy`](https://github.com/Carlosespicur/tokamak/tree/legacy) branch holds
the original code as imported into this repository, including its history up to
March 2010 (library version 1.0.5). Use it as the reference to compare against.

## Repository layout

| Path             | Contents                                                    |
| ---------------- | ----------------------------------------------------------- |
| `include/`       | Public headers          |
| `tokamaksrc/`    | Library sources and project files                           |
| `d3dapp/`        | Direct3D 9 sample applications and their models             |
| `tools/`         | `adjacency`, a generator of convex hull data                |
| `documentation/` | Original HTML documentation and API reference               |
| `lib/`           | Prebuilt Windows libraries                                  |

## Initial setup

You need Git and Python with [`pipx`](https://pipx.pypa.io/stable/index.html).

1. Clone the repository:

   ```sh
   git clone https://github.com/Carlosespicur/tokamak.git
   cd tokamak
   ```

2. Install [pre-commit](https://pre-commit.com) and enable the Git hooks. This
   is needed once per clone:

   ```sh
   pipx install pre-commit
   pre-commit install --install-hooks 
   ```

### Commit messages

Commit messages must follow
[Conventional Commits](https://www.conventionalcommits.org):

```text
<type>(<optional scope>): <description>
```

For example, `fix(solver): avoid division by zero`.

### Changelog

[`CHANGELOG.md`](CHANGELOG.md) is generated from the commit messages with
[git-cliff](https://git-cliff.org) on every push to `main`. Do not edit it by
hand, as your changes would be overwritten.

## Building

The original code targets Windows and Visual C++:

- Library: `tokamaksrc/tokamak.sln` (static) or `tokamaksrc/tokamakdll.vcproj` (DLL).
  A Code::Blocks project (`tokamaksrc/tokamak.cbp`) is also provided.
- Samples: `d3dapp/d3dapp.sln`, which requires the DirectX 9 SDK.
- `tokamak-premake.zip` contains Premake scripts and generated project files,
  contributed by Adrian Boeing.

These instructions describe the files shipped with the original code; this fork
has not yet verified that they build with current toolchains.

## License

Tokamak Physics Engine is Copyright (c) 2002-2007, David Lam. It can be
redistributed under **either the BSD license or the zlib license**, at your
choice. The full text of both is in [`license.txt`](license.txt).

Changes made in this fork are offered under the same two licenses.

The following parts have their own authors and terms:

- `d3dapp/dxut/` is Microsoft's DirectX Utility Toolkit (DXUT),
  Copyright (c) Microsoft Corporation. It is not covered by `license.txt`.
- `tools/adjacency/` (Copyright Tokamak Ltd. 2003) uses the
  [Qhull](http://www.qhull.org) library, which has its own license.

## Credits

- **David Lam**: author of Tokamak Physics Engine.
- **James Chen (Kenshin)**: moved the sources to version control and added samples.
- **Cameron Villers**: Linux-friendly syntax changes and Code::Blocks project.
- **Adrian Boeing**: Premake build files.

The original distribution notes are preserved in [`readme.txt`](readme.txt).
