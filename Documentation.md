# Documentation

## Build

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

## CLI Commands

- `pypp build file.pypp`
- `pypp compile file.pypp`
- `pypp run file.pypp`
- `pypp run-bytecode file.ppbc`
- `pypp compile-exe file.pypp --out file.exe`
- `pypp install-path`

## Language Basics

- Variables: `let x = 5`
- Control flow:
  - `if cond: ... end`
  - `while cond: ... end`
- Imports:
  - `import module as m`
- Objects:
  - `let p = { name: "Rhea", hp: 100 }`
  - `print(p.name)`

## Example Files

- `examples/pong_live.pypp`
- `examples/gx3d_live.pypp`
- `examples/import_objects_demo.pypp`

Back: [[3D-Graphics]]  
Next: [[Extras]]
