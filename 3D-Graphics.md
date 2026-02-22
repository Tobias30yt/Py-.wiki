# 3D Graphics (`gx3d`)

`gx3d` is the built-in wireframe 3D module in `py++`.

It projects 3D primitives into the active `gfx` framebuffer/window.

## Rendering Model

- Wireframe only (currently cubes)
- Perspective projection
- Camera translation
- Object Euler rotation (degrees)
- Draw output through `gfx.line`

## API Reference

- `gx3d.reset()`
  - Resets camera/rotation/FOV to defaults
- `gx3d.camera(x, y, z)`
  - Sets camera position
- `gx3d.fov(fov)`
  - Sets projection scale (larger -> stronger perspective scale)
- `gx3d.rotate(rx, ry, rz)`
  - Sets current object rotation in degrees
- `gx3d.cube(x, y, z, size, r, g, b)`
  - Draws wireframe cube centered at `(x,y,z)`

## Prerequisite

Before calling any `gx3d` draw function:
- initialize graphics with `gfx.open(...)` or `gfx.window(...)`

## Minimal Live Demo

```pypp
gfx.window(800, 480, "gx3d")
gx3d.reset()
gx3d.camera(0, 0, -320)
gx3d.fov(360)

let a = 0
while gfx.closed() == 0:
  gfx.poll()
  if gfx.key_down(27) == 1:
    gfx.close()
  end

  gfx.clear(8, 12, 20)
  gx3d.rotate(a, a / 2, a / 3)
  gx3d.cube(0, 0, 120, 120, 255, 230, 140)
  gfx.present()
  let a = a + 2
  time.sleep_ms(16)
end
```

## Multi-Object Scene Pattern

```pypp
gfx.clear(10, 14, 24)
gx3d.rotate(20, 35, 0)
gx3d.cube(0, 0, 140, 110, 255, 220, 140)
gx3d.cube(-140, 0, 260, 80, 120, 200, 255)
gx3d.cube(140, 0, 260, 80, 120, 255, 180)
gfx.present()
```

## Current Limits

- no filled triangles
- no depth buffer
- no textures/materials/lights

## Planned Next 3D Steps

- filled triangle rasterizer
- Z-buffer
- mesh loading
- camera controls (free-fly)
- sprite/texture support in 2.5D

Back: [[Graphics]]  
Next: [[Documentation]]  
Home: [[Home]]
