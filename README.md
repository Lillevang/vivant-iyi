# vivant-iyi

Small programmatic animations for [iyi](https://iyi.dev): draw each frame as
SVG on a `Canvas`, let a `Timeline` decide which step of your simulation every
frame shows, and `render` them to a GIF with ffmpeg. Ported from the Crystal
shard [vivant](https://github.com/lillevang/vivant); plain iyi, nothing here
needs `--crystal`.

It needs `ffmpeg` on the `PATH`, built with librsvg.

## Use

```
iyi get github.com/lillevang/vivant-iyi
```

```crystal
import github.com/lillevang/vivant-iyi/canvas::{Canvas}
import github.com/lillevang/vivant-iyi/timeline::{Timeline}
import github.com/lillevang/vivant-iyi/renderer::{render}
import github.com/lillevang/vivant-iyi/ease::{ease, lerp}

timeline = Timeline.even(4, 0.4, lead_in: 0.2, hold: 0.4)
render("dot.gif", timeline, fps: 20) do |frame|
  canvas = Canvas.new(240, 80, background: "#111")
  canvas.circle(lerp(30, 210, ease(frame.position / 4)), 40, 14, fill: "tomato")
  canvas.text(120, 74, "step #{frame.step + 1}", size: 12, fill: "#eee", anchor: "middle")
end.or_panic
```

| Import path under the package | What it has                                                       |
| ----------------------------- | ----------------------------------------------------------------- |
| `canvas`                      | `Canvas`: `rect`, `circle`, `line`, `polygon`, `text`, `viewport` |
| `timeline`                    | `Timeline` (`even`, `paced`, `weighted`) and `Frame`              |
| `renderer`                    | `render`, and `Renderer`, `Sink`, `RenderError` underneath it     |
| `ease`                        | `lerp`, `ease`, `phase`, `clamp01`                                |

A frame has a `step` (which step of the simulation is in progress), a
`progress` through it from 0.0 to 1.0, and a `position` that adds the two.
`Timeline.paced` keeps the first and last steps slow enough to follow and
squeezes everything between them into a blur.

## What differs from the Crystal shard

- `Vivant.render`, `Vivant.ease` and the rest are plain functions you import
  by name; there is no `Vivant` namespace.
- `render` answers `Nil | RenderError` instead of raising: finish the call
  with `.or_panic`, or handle the error. A missing ffmpeg, an ffmpeg failure
  and "no frames" all arrive that way.
- The block given to `render` returns a `Canvas`, and `Canvas#text` takes a
  `String`.
- A `Timeline` with no steps panics.
- An output path is a `String`.

## Tests

```
iyi test       # every spec/*_test.iyi, from the package root
```

The renderer tests run ffmpeg. `examples/try.iyi` is the snippet above as a
program: `iyi run examples/try.iyi`.

## License

MIT. See [LICENSE](LICENSE).
