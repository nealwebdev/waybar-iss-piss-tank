# waybar-iss-piss-tank

A Waybar custom module that shows how full the International Space Station's
urine tank is, live from NASA's public Lightstreamer telemetry.

Inspired by [pISSStream](https://github.com/Jaennaet/pISSStream), but native to
the Linux/Wayland bar stack. Pure standard library — no pip dependencies.

![screenshot placeholder](docs/screenshot.png)

## Features

- **Live Urine Processor Assembly fill level** (NODE3000005) from NASA's ISSLIVE
  Lightstreamer feed.
- **Visual tank gauge** in the bar: `▏▅▕ 58%` — walls + 8-step fill block.
- **Rich tooltip** with altitude, orbital velocity, lat/lon, day/night
  visibility, and an ASCII mini-map with a live ISS marker.
- **Graceful offline handling**: caches the last successful fix for up to 6
  hours, so the tooltip keeps showing useful data when the upstream APIs are
  flaky.
- **Color state**: cyan (<70%), amber (≥70%), red (≥90%).

## Requirements

- Waybar
- Python 3 (standard library only)
- A Nerd Font for the tooltip icons (Font Awesome glyphs). Known-good:
  CaskaydiaMono Nerd Font.

## Install

```bash
install -Dm755 iss-piss-tank ~/.local/bin/iss-piss-tank
```

Then add the module to `~/.config/waybar/config.jsonc`:

```jsonc
"modules-right": ["custom/iss-piss", /* ... */],

"custom/iss-piss": {
    "exec": "iss-piss-tank",
    "return-type": "json",
    "interval": 300,
    "tooltip": true,
    "on-click": "xdg-open https://iss-mimic.github.io/Mimic/"
}
```

And style to taste in `~/.config/waybar/style.css`:

```css
#custom-iss-piss          { margin: 0 10px 0 2px; padding: 0 4px; color: #6fb7c7; }
#custom-iss-piss.warning  { color: #d6a86c; }
#custom-iss-piss.critical { color: #a55555; }
#custom-iss-piss.error    { opacity: 0.45; }
```

Restart Waybar and you're done.

## Data sources

- **Urine tank level**: NASA ISSLIVE Lightstreamer public feed
  (`push.lightstreamer.com` / adapter `ISSLIVE` / item `NODE3000005`). The
  script speaks Lightstreamer's older text transport protocol directly, using
  only Python's stdlib.
- **Orbital state** (altitude, velocity, lat/lon, visibility): the free
  [wheretheiss.at](https://wheretheiss.at/) API.

The interval is 300s (the minimum Lightstreamer's public feed tolerates before
rate-limiting).

## License

MIT
