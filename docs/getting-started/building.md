# Building the library

The original code targets Windows and Visual C++:

- Library: `tokamaksrc/tokamak.sln` (static) or `tokamaksrc/tokamakdll.vcproj`
  (DLL). A Code::Blocks project (`tokamaksrc/tokamak.cbp`) is also provided.
- Samples: `d3dapp/d3dapp.sln`, which requires the DirectX 9 SDK.
- `tokamak-premake.zip` contains Premake scripts and generated project files,
  contributed by Adrian Boeing.

!!! warning
    These instructions describe the files shipped with the original code. This
    fork has not yet verified that they build with current toolchains.
