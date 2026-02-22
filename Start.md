# py++ Wiki Start

Welcome to the `py++` wiki.

This project is a compiled language/runtime with:
- bytecode + VM execution
- live 2D graphics (`gfx`)
- basic 3D wireframe rendering (`gx3d`)
- module imports and object literals
- standalone EXE packaging

## Pages

- [Graphics](Graphics.md)
- [3D Graphics](3D-Graphics.md)
- [Documentation](Documentation.md)
- [Extras](Extras.md)

## Quick Start

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
.\build\Release\pypp.exe run examples\pong_live.pypp
```

Next: [Documentation](Documentation.md)

