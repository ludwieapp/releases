# Themes

A theme is a look of your own, or one someone made and shared: the studio's colours, written in a small file. The
studio comes with two looks, **Dark** and **Light**, and wears any theme you add beside them.

## Wearing one

**?** > **Look** > **Add a theme…** chooses a theme file (a `.json`). The studio wears it at once and keeps it: in the app,
as a file in the `themes` folder of ludwie's settings (`~/Library/Application Support/ludwie/themes` on a Mac,
`~/.config/ludwie/themes` on Linux, `%APPDATA%\ludwie\themes` on Windows); in a browser, in the page's storage. The
themes you added are listed under **Look**, and in the look's menu at the right end of the transport bar, beside
Dark, Light and As the system is. The studio wears the theme you chose the next time it opens, too. A theme of the same
name as one already added takes its place.

## Making one

**?** > **Look** > **Copy this look as a theme** copies the look you wear now as a theme file, every colour in it, named
"Dark (mine)" or after the theme. Paste it into a file ending in `.json`, change its name and the colours you want,
and add it. A theme need not name every colour: those it leaves out are its base look's. So a theme can be as small as

```json
{
  "ludwie_theme": 1,
  "name": "Ember",
  "base": "dark",
  "colors": { "accent": "#ff5500", "playhead": "#ffd0a0" }
}
```

- **`ludwie_theme`** is the theme format, 1 today. Every later studio reads every earlier format.
- **`name`** is how the theme is listed (up to 60 characters).
- **`base`** is the look it is drawn on, `dark` or `light`: the colours it leaves out are that look's, and it decides
  how the tracks' and the sections' colours are shaded (at a clean middle shade on a light theme, as the light look
  draws them).
- **`colors`** holds the colours, each as `#rrggbb`, or `#rrggbbaa` to be see-through, and two numbers. A name the studio
  does not know (a colour a later studio added) is left out and said when the theme is added, never refused.

| colour | what it colours |
|---|---|
| `bg` | the window behind everything |
| `canvas` | what the arrangement draws the music on |
| `panel` | the panels |
| `raised`, `raised_hi` | what stands on a panel (a card, a menu), and the same under the pointer |
| `well` | what sits sunk in a panel: a fader's track, a meter, a knob's arc, the roll, a block of code |
| `field` | a field you type in |
| `cell`, `cell_alt` | an empty cell of a grid (a step that does not play), and every other beat's |
| `control`, `control_hi` | a control, and a control under the pointer |
| `line`, `line_soft` | the lines that divide, the strong ones and the soft ones |
| `text`, `text_dim`, `text_faint` | text, quieter text, and the quietest (keep it readable: at least 4.5:1 against the panels) |
| `accent` | the accent: what is chosen, the main button |
| `good`, `warn`, `bad` | the verdict's colours, and what went well, needs a look, or failed |
| `lcd`, `lcd_text`, `info` | the transport's display, its figures, and its colour off the display (the genre, the verdict's notes) |
| `playhead` | the playhead |
| `solo` | a track soloed |
| `strong` | the strongest ink, which a control under the pointer is drawn in |
| `edge` | the edge of a quiet control, a field above all (none on the dark look) |
| `faint_bg`, `hover_line`, `pressed` | what egui draws itself: the faintest fill, the outline under the pointer, a control pressed |
| `lcd_hold` | how much ink the display's quieter figures keep, 0 to 1 |
| `shadow` | how dark the shadows are, 0 to 255 |

The tracks' and the sections' colours (a kick's, a chorus's) are the studio's in every theme, so that the same
instrument reads the same everywhere.

The studio's dark look, as a theme file, every colour named:

```json
{
  "ludwie_theme": 1,
  "name": "Dark",
  "base": "dark",
  "colors": {
    "bg": "#0c1220",
    "canvas": "#0c1220",
    "panel": "#141b2b",
    "raised": "#1b2436",
    "raised_hi": "#232d42",
    "well": "#080d18",
    "field": "#080d18",
    "cell": "#141b2b",
    "cell_alt": "#19212f",
    "control": "#1f2839",
    "control_hi": "#29334a",
    "line": "#2a3346",
    "line_soft": "#19212f",
    "text": "#e8ecf0",
    "text_dim": "#aab2bd",
    "text_faint": "#8d96a3",
    "accent": "#8fc3b3",
    "good": "#7ccf95",
    "warn": "#e8c46a",
    "bad": "#f08a80",
    "lcd": "#070b14",
    "lcd_text": "#a9dccc",
    "info": "#93b8dc",
    "playhead": "#f6e3c8",
    "solo": "#f0cd5c",
    "strong": "#ffffff",
    "edge": "#00000000",
    "faint_bg": "#111827",
    "hover_line": "#3a4660",
    "pressed": "#323d55",
    "lcd_hold": 0.25,
    "shadow": 150
  }
}
```
