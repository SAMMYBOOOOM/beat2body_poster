# Beat2Body poster (ELEC/COMP 576, Fall 2026)

Poster for **Beat2Body: Music- and Genre-Conditioned 2D Dance Generation**
(YinHsuan Hsu, Yi Xin, Sizhe Zhang). Code and data: <https://github.com/novaz03/beat2body>.

## Build

Compile `poster.tex` with **LuaLaTeX**, twice (Overleaf: set the compiler to LuaLaTeX). The theme needs the
[Raleway](https://fonts.google.com/specimen/Raleway) and [Lato](https://fonts.google.com/specimen/Lato) fonts
(both preinstalled on Overleaf). Locally: `latexmk -lualatex poster.tex`.

Size: 122 x 91 cm, `scale=1.2` (body text 30 pt).

## Layout

| Path | Content |
|---|---|
| `poster.tex` | the poster |
| `beamerthemegemini.sty`, `beamercolorthememsu.sty` | Gemini theme with the MSU colours |
| `figures/pipeline_pose.png` | Figure 1: video frame, pose estimator, cleaned skeleton |
| `figures/architecture.pdf` | Figure 2: the generation model |
| `figures/results_runs.png` | Figure 3: realism and speed across runs |
| `figures/filmstrip.png` | Figure 4: real vs generated dance |
| `figures/guidance_sweep.png` | alternative to Figure 4 (commented out in `poster.tex`) |
| `logos/logo.png`, `demonstration/qrcode.png` | Rice logo, QR code to the videos |

All figures are generated in the code repository by `python reports/poster/make_figures.py`; Figure 2 is a TikZ
drawing (`reports/poster/figures/architecture.tex`) compiled to PDF there. To update a figure, regenerate it there
and copy it into `figures/`. Numbers on the poster come from `reports/2026-12-01_report/` and `docs/MODELS.md` in
that repository.

## Credits

Template: [Gemini](https://github.com/anishathalye/gemini) beamerposter theme by Anish Athalye, MIT licence
(`LICENSE.md`).
