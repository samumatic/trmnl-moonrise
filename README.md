# <img src="docs/icon.svg" alt="Moonrise & Moonset icon" width="40" align="right"> Moonrise & Moonset

When the moon rises and sets today at your location, for [TRMNL](https://trmnl.com) e-paper displays, with the moon drawn in its current phase.

**[Install on TRMNL](https://trmnl.com/recipes/moonrise-moonset-535892)**

![Full layout](docs/full.png)

| Portrait | TRMNL X | Half (vertical) |
|---|---|---|
| ![Portrait](docs/portrait.png) | ![TRMNL X](docs/trmnl-x.png) | ![Half vertical](docs/half_vertical.png) |

| Half (horizontal) | Quadrant |
|---|---|
| ![Half horizontal](docs/half_horizontal.png) | ![Quadrant](docs/quadrant.png) |

## Features

- Moonrise and moonset to the minute
- The moon in its phase, with phase name, how much is lit and its age
- A day bar showing when the moon is up and when it is night
- Next full and new moon, and rise and set for the coming week
- Works in the far north and south, where the moon can stay up or down all day
- German or English, 24-hour or 12-hour times
- All four TRMNL layouts, in portrait and on TRMNL X

## Setup

Add the plugin to TRMNL and pick your location. No account or API key needed.

## Data

The moon is computed in the plugin after Jean Meeus, *Astronomical Algorithms* (2nd ed., 1998). Checked against the [US Naval Observatory](https://aa.usno.navy.mil/data/RS_OneDay) for five cities on 76 dates in 2026: rise, set and phases within a minute.

Sunrise and sunset for the day bar: [Weather data by Open-Meteo.com](https://open-meteo.com/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Not affiliated with or endorsed by the USNO or Open-Meteo.

## Development

Uses [trmnlp](https://github.com/usetrmnl/trmnlp) through Docker:

```sh
bin/trmnlp serve   # live preview at http://localhost:4567
bin/trmnlp lint
bin/trmnlp test
```

## License

[MIT](LICENSE)
