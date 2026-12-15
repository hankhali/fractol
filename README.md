# fract-ol

A fractal explorer written in C with the MiniLibX graphics library, built at 42 Abu Dhabi (graded 120/100 with the bonus).

It draws the **Mandelbrot** set and **Julia** sets pixel by pixel and lets you zoom into them in real time.

## Run it

```bash
make
./fractol Mandelbrot
./fractol Julia -0.8 0.156     # both values between -2 and 2
```

## Controls

| Key | Action |
|---|---|
| Mouse wheel | Zoom in and out |
| Arrow keys | Move around |
| `+` / `-` | More or fewer iterations (more detail) |
| `Esc` | Quit |

## What I learned

Complex-number maths, colouring by escape time, writing pixels straight into an image buffer for speed, and handling window and input events.

---

© 2026 Hanieh Khaled
