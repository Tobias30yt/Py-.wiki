# 3D Graphics (`gx3d`)

`gx3d` is the wireframe 3D layer built on top of `gfx`.

## API

- `gx3d.reset()`
- `gx3d.camera(x, y, z)`
- `gx3d.fov(fov)`
- `gx3d.rotate(rx, ry, rz)`
- `gx3d.cube(x, y, z, size, r, g, b)`

## Minimal Example

```pypp
gfx.window(800, 480, "gx3d")
gx3d.reset()
gx3d.camera(0, 0, -320)
gx3d.fov(360)

let a = 0
while gfx.closed() == 0:
  gfx.poll()
  gfx.clear(8, 12, 20)
  gx3d.rotate(a, a / 2, a / 3)
  gx3d.cube(0, 0, 120, 120, 255, 230, 140)
  gfx.present()
  let a = a + 2
  time.sleep_ms(16)
end
```

Back: [[Graphics]]  
Next: [[Documentation]]
