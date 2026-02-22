# Graphics (`gfx`)

`gfx` is the 2D graphics module in `py++`.

## Core Window/Loop API

- `gfx.window(w, h, "title")`
- `gfx.poll()`
- `gfx.present()`
- `gfx.closed()`
- `gfx.close()`
- `gfx.key_down(keycode)`

## Drawing API

- `gfx.clear(r, g, b)`
- `gfx.pixel(x, y, r, g, b)`
- `gfx.line(x1, y1, x2, y2, r, g, b)`
- `gfx.rect(x, y, w, h, r, g, b)`
- `gfx.rect_outline(x, y, w, h, r, g, b)`
- `gfx.circle(x, y, radius, r, g, b)`

## Image Export

- `gfx.save("file.ppm")`
- `gfx.save_frame("prefix", frame_index)`

## Example Loop

```pypp
gfx.window(640, 360, "demo")
while gfx.closed() == 0:
  gfx.poll()
  gfx.clear(10, 14, 24)
  gfx.rect(50, 50, 120, 60, 255, 120, 80)
  gfx.present()
  time.sleep_ms(16)
end
```

Back: [Start](Start.md)  
Next: [3D Graphics](3D-Graphics.md)

