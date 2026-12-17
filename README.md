# Sun Weather Card

<br>

[![Marketplace](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg)](https://www.home-assistant.io/integrations/marketplace)
[![GitHub Release](https://img.shields.io/github/v/release/korova-sq/sun-weather-card)](https://github.com/korova-sq/sun-weather-card/releases)
[![GitHub Stars](https://img.shields.io/github/stars/korova-sq/sun-weather-card?style=flat)](https://github.com/korova-sq/sun-weather-card/stargazers)
[![Downloads](https://img.shields.io/github/downloads/korova-sq/sun-weather-card/total?style=flat&label=downloads)](https://github.com/korova-sq/sun-weather-card/releases)
[![Downloads@latest](https://img.shields.io/github/downloads/korova-sq/sun-weather-card/latest/total?style=flat&label=downloads%40latest)](https://github.com/korova-sq/sun-weather-card/releases/latest)
[![GitHub Issues](https://img.shields.io/github/issues/korova-sq/sun-weather-card?style=flat)](https://github.com/korova-sq/sun-weather-card/issues)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-korova.sq-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/korova.sq)

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/banner.png" alt="Sun Weather Card" />
</p>

<br>

## 🤔 What is Sun Weather Card?

Sun Weather Card is a weather card for [Home Assistant](https://www.home-assistant.io/) that puts the whole day at a glance: an animated current‑conditions header, a sunrise/sunset arc, and daily or hourly forecasts shown as iOS‑style bars or a smooth line graph.

Most weather cards on HACS show the forecast as a plain list. This card focuses on a clean, iOS‑inspired look — with the sun's path, animated icons and a fully visual editor — designed for dashboards where you want the weather to look good and read instantly, without touching YAML.

## ✨ Features

- 🌤️ **Current conditions header** – time, date, animated weather icon, current temperature, today's high/low and the location name.
- 🌅 **Sunrise/sunset display** – shown as a curved **arc** or a flat **bar**, with the sun moving by day and the moon travelling the arc at night. Optional countdown to the next sunrise/sunset.
- 📊 **Configurable details** – pick which attributes to show below the arc (humidity, pressure, wind, precipitation, UV, sunrise/sunset and more), shown as a tidy grid. Each attribute is shown only if your weather integration provides it.
- 📅 **Daily & hourly forecast** – choose `daily` or `hourly`.
- 📈 **Four forecast layouts** – iOS‑style **bars**, a smooth **graph** (with max/min lines for daily), a slim **compact** strip, or **none** (keep just the day row). Precipitation can be shown as bars in the graph.
- 🔎 **Plot any attribute** – show temperature, apparent temperature, dew point, humidity, pressure, wind speed, cloud cover, UV index, precipitation or precipitation probability on both the bars and the graph. An optional in‑card selector (dropdown or chips) lets viewers switch attribute on the fly.
- 🌈 **Dynamic colouring** – colour the bars and graph by value: a cold→warm gradient for temperatures, the WHO scale for UV index, or a flat accent colour (one toggle for both).
- 🎨 **Original animated SVG icons** for sun, moon, clouds, rain, snow, fog, wind and lightning. No external assets — animations can be turned off for lower-end devices.
- 🖼️ **Flexible background** – go transparent to blend into the dashboard, set a background image with an adjustable light/dark overlay, or apply a solid colour / CSS gradient — with a light‑text option for dark backgrounds.
- 🌇 **Dynamic weather background** – an optional sky that matches the current condition and time of day (clear, cloudy, rain, storm, snow, fog… plus day/night and golden hour), fading softly into the card. Choose how far it extends: just the header, header + sun arc, or the whole card.
- 🔧 **Custom sensors** – add any entity (or a specific attribute of it, e.g. the sun's elevation or next dawn) to the details, with an optional name, icon and decimal rounding. Shown as a tidy 4‑column grid or a left‑aligned flow; names can be displayed under each value or on tap.
- 🌍 **Multi‑language** – card content in Italian, English, German, Dutch, French, Polish, Swedish, Portuguese, Russian or Slovak, or follow your Home Assistant system language. The UI editor follows the card language.
- 👆 **Tap / hold / double‑tap actions** – standard Home Assistant actions (more‑info, navigate, url, perform‑action, toggle).
- 👁️ **Show only what you need** – time, date and the sun display (arc/bar/none) can each be turned on or off, and you choose exactly which detail attributes to display.
- 🛠 **Visual editor** – configure everything without touching YAML.

---

## 📸 Screenshots

### Weather background & animations

| | |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/bg-sunny.gif" width="300" /> | <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/bg-clear-night.gif" width="300" /> |
| Day — Sunny | Night — Clear |
| <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/bg-rainy.gif" width="300" /> | <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/bg-thunderstorm.gif" width="300" /> |
| Rainy | Thunderstorm |
| <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/bg-snow.gif" width="300" /> | <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/bg-cloudy.gif" width="300" /> |
| Snow | Cloudy |

*The background covers every weather condition HA reports (fog, hail, windy, snowy-rainy, lightning-rainy…), with day/night variants where it makes sense.*

### Forecast — bars

| | |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/01-daily-bars.png" width="250" /> | <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/02-hourly-bars.png" width="250" /> |
| Daily | Hourly |

### Forecast — graph

| | |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/03-daily-graph.png" width="250" /> | <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/04-hourly-graph.png" width="250" /> |
| Daily | Hourly |

### Compact layout

<img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/05-compact.png" width="250" />

### Sun display — arc or bar

| | |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/06-arc.png" width="250" /> | <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/07-bar.png" width="250" /> |
| Arc | Bar |

### Themes

The card automatically follows your Home Assistant theme — light or dark.

| | |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/08-theme-light.png" width="250" /> | <img src="https://raw.githubusercontent.com/korova-sq/sun-weather-card/main/images/09-theme-dark.png" width="250" /> |
| ☀️ Light theme | 🌙 Dark theme |

---

## Installation

### Marketplace / HACS (recommended)

Sun Weather Card is available in the default store.

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=korova-sq&repository=sun-weather-card&category=plugin)

**Home Assistant 2026.11 or newer** — HACS is now built into Home Assistant as the **Marketplace**:

1. Open **Settings → Marketplace** and search for **Sun Weather Card**.
2. Open it and click **Download**.
3. Reload your browser (hard refresh).

**Older versions (2026.10 or earlier)** — use **HACS**:

1. Open **HACS** and search for **Sun Weather Card**.
2. Open it and click **Download**.
3. Reload your browser (hard refresh).

### Manual

1. Download `sun-weather-card.js` from the latest release.
2. Copy it to `config/www/`.
3. Add it as a dashboard resource:
   - **Settings → Dashboards → ⋮ → Resources → Add resource**
   - URL: `/local/sun-weather-card.js`
   - Type: **JavaScript Module**
4. Reload your browser (hard refresh).

---

## Usage

Add the card from the dashboard card picker (it shows a live preview), or in YAML:

```yaml
type: custom:sun-weather-card
entity: weather.your_weather_entity
```

That's the minimum needed. Everything else is optional and has sensible defaults.

---

## Configuration

All options can be set from the visual editor or in YAML.

| Option | Type | Default | Description |
|---|---|---|---|
| `entity` | string | **required** | Your `weather.*` entity. |
| `sun_entity` | string | `sun.sun` | Sun entity used for the sunrise/sunset arc. |
| `location` | string | *auto* | Location name shown under the condition. Empty = taken automatically. |
| `language` | string | `system` | Card language: `system`, `it`, `en`, `de`, `nl`, `fr`, `pl`, `sv`, `pt`, `ru` or `sk`. |
| `time_format` | string | `24` | `24` or `12` hour clock. |
| `show_time` | boolean | `true` | Show the clock. |
| `show_date` | boolean | `true` | Show the date. |
| `sun_style` | string | `arc` | Sun display below the header: `arc` (curved path), `bar` (flat progress bar) or `none`. Replaces the old `show_arc` toggle (which still works: `show_arc: false` = `none`). |
| `show_sun_countdown` | boolean | `false` | Show a "sunset in …/sunrise in …" countdown next to the sun arc/bar. |
| `current_temp_entity` | string | — | Entity ID of an outdoor temperature sensor. When set, its reading replaces the weather temperature for the current-temperature display. |
| `summary_entity` | string | — | Entity that provides a descriptive text summary shown between the current conditions and the sun arc. Can be a plain text sensor (e.g. `sensor.weather_summary`) or your `weather.*` entity when it exposes a summary attribute. If the resolved text is empty or `unavailable`, the box stays hidden. |
| `summary_attribute` | string | — | When `summary_entity` is set, name of the string attribute to read from it (e.g. `forecast_summary`). Leave empty to use the entity's state. The editor auto-populates a dropdown with the entity's string attributes. |
| `current_temp_decimals` | number | `1` | Decimal places for the current temperature (the large number). `0` = integer, `1` = one decimal. |
| `forecast_temp_decimals` | number | `0` | Decimal places for forecast temperatures (max/min labels and graph). `0` = integer, `1` = one decimal. |
| `animated_icons` | boolean | `true` | Animate the weather icons. Set to `false` for static icons (lighter on slow devices). |
| `transparent` | boolean | `false` | Transparent background — the card blends into the dashboard (no background, border or shadow). |
| `background_image` | string | *none* | Background image URL or `/local/…` path. |
| `background_overlay` | number | `0` | Overlay over the background image, from `-1` (light) through `0` (none) to `1` (dark), for text readability. |
| `background_css` | string | *none* | Solid colour or CSS gradient behind the card (e.g. `#1b2a4a` or `linear-gradient(135deg,#1a2a3a,#2d4a63)`). |
| `light_text` | boolean | `false` | Switch all text to a light colour — for dark backgrounds. |
| `weather_background` | string | `none` | Dynamic sky background from the current condition + sun position. `none`, `header`, `header_arc` (header + sun arc/bar) or `full` (whole card). Dissolves into the card with a smooth fade; text colour adapts automatically. |
| `weather_background_animated` | boolean | `false` | Add a subtle animation layer matched to the condition (rain, snow, clouds, fog, stars at night, sun glow, lightning). Requires `weather_background` to be set. Respects reduced-motion. |
| `weather_background_inset` | number | `0` | Transparent margin (px) around the sky background, for neumorphic / inset themes. `0`–`40`. |
| `weather_background_sky` | boolean | `true` | When `weather_background` is on, show the coloured sky behind the card. Set to `false` to keep only the weather animations (rain, snow, clouds, stars…) over your own background or theme. |
| `forecast_type` | string | `daily` | `daily` or `hourly`. |
| `forecast_layout` | string | `bars` | `bars`, `graph`, `compact` (slim horizontal strip) or `none` (hide bars/graph, keep the day row). |
| `forecast_attribute` | string | `temperature` | Which attribute the bars/graph plot: `temperature`, `apparent_temperature`, `dew_point`, `humidity`, `pressure`, `wind_speed`, `cloud_coverage`, `uv_index`, `precipitation` or `precipitation_probability`. |
| `show_forecast_attribute_toggle` | boolean | `false` | Show an in‑card selector to switch the plotted attribute. |
| `forecast_attribute_toggle_style` | string | `dropdown` | Selector style when the toggle is on: `dropdown` or `chips`. |
| `forecast_attributes` | list | *all available* | Which attributes the selector offers; the `forecast_attribute` default is always included. |
| `color_by_value` | boolean | `true` | Colour the bars and graph by value: temperature gradient, WHO scale for UV, flat accent colour otherwise. Off = flat accent colour. Replaces `graph_color_by_temp` (still honoured as a fallback). |
| `graph_precip_bars` | boolean | `false` | In the `graph` layout, show precipitation as scaled bars instead of plain text labels. |
| `precipitation_decimals` | number | `0` | Decimal places for precipitation amounts (bars, graph and details). `0` = integer (`32 mm`), `1` = one decimal (`32.1 mm`). Per‑attribute override still works via `{ attribute: precipitation, decimals: N }` in `details`. |
| `forecast_days` | number | `7` | Number of days to load (daily). |
| `forecast_hours` | number | `24` | Number of hours to load (hourly). |
| `visible_rows` | number | *all* | How many rows/columns stay visible; the rest scrolls. Empty = show all. |
| `show_forecast_precipitation` | boolean | `true` | Show rain (mm) per day when provided. |
| `show_forecast_toggle` | boolean | `false` | Show an in‑card Daily/Hourly toggle. |
| `details` | list | *(none)* | Attributes to show below the arc (see below). |
| `custom_details` | list | *(none)* | Extra entities to show in the details (see below). |
| `show_sensor_names` | boolean | `false` | Show the custom sensor name under each value. When off (default), the name appears on tap. |
| `custom_details_flow` | boolean | `false` | Custom sensors layout. Off (default) = a tidy 4‑column grid; long values are truncated with `…`. On = left‑aligned flow where each cell fits its content — good for long dates or names. |
| `tap_action` | action | `more-info` | Standard HA action. |
| `hold_action` | action | – | Standard HA action. |
| `double_tap_action` | action | – | Standard HA action. |

### Details

Add any of these to the `details` list, in the order you want them shown. An item appears only if your integration provides that value.

`humidity`, `pressure`, `wind_speed`, `wind_bearing`, `wind`, `wind_full`, `precipitation`, `precipitation_probability`, `sunrise`, `sunset`, `visibility`, `apparent_temperature`, `cloud_coverage`, `uv_index`, `dew_point`

The four wind slots cover different needs and can be mixed freely:

| Slot | Shows | Example |
|---|---|---|
| `wind_speed` | speed only | `6 km/h` |
| `wind_bearing` | direction only, as a rotated GPS‑style arrow (compass icon fallback if the bearing isn't numeric) | ↗ |
| `wind` | speed with a direction arrow (no text) | `6 km/h` with arrow icon |
| `wind_full` | speed + direction arrow + cardinal label | `6 km/h (NE)` with arrow icon |

For numeric attributes you can optionally round the displayed value by writing the item as an object:

```yaml
details:
  - humidity
  - attribute: pressure
    decimals: 1
  - wind
```

The visual editor exposes a decimal field automatically for each numeric attribute.

### Forecast text summary

The `summary_entity` / `summary_attribute` pair lets you show a descriptive text summary between the current conditions and the sun arc.

**When your weather integration provides a summary natively** — for example Environment Canada exposes a `Summary` sensor with text like *"Tonight. Rain ending this evening then cloudy with 60 percent chance of showers. Fog patches dissipating this evening. Amount 10 to 15 mm. Wind south 20 km/h gusting to 40 becoming southwest 40 gusting to 60 this evening. Low plus 2."* — just point `summary_entity` at that sensor:

```yaml
summary_entity: sensor.amherst_summary
```

When the summary lives in an attribute of your weather entity instead, set both fields:

```yaml
summary_entity: weather.home
summary_attribute: forecast_summary
```

**When your integration doesn't provide a summary** (most European services, including Met.no, Open‑Meteo and iLMeteo, expose only numeric data), you can build one yourself. Two ways:

**Easiest — use a Helper (no YAML)**

1. **Settings → Devices & services → Helpers → + Create Helper**
2. Pick **Template → Template a sensor**
3. Give it a name (e.g. `Weather Summary`)
4. In the state template, paste something like:
   ```jinja
   {% set w = states('weather.home') %}
   {% set t = state_attr('weather.home', 'temperature') %}
   {% set h = state_attr('weather.home', 'humidity') %}
   {% set ws = state_attr('weather.home', 'wind_speed') %}
   Oggi {{ w }}, {{ t }}°C, umidità {{ h }}%, vento {{ ws }} km/h.
   ```
5. Save — the new `sensor.weather_summary` is created live (no restart).
6. In the card's editor, pick it in "Forecast summary — entity".

**Alternative — via YAML**

If you prefer configuration files (or want to version-control it in git), add this to `configuration.yaml`:

```yaml
template:
  - sensor:
      - name: "Weather Summary"
        state: >-
          {% set w = states('weather.home') %}
          {% set t = state_attr('weather.home', 'temperature') %}
          {% set h = state_attr('weather.home', 'humidity') %}
          {% set ws = state_attr('weather.home', 'wind_speed') %}
          Oggi {{ w }}, {{ t }}°C,
          umidità {{ h }}%,
          vento {{ ws }} km/h.
```

Then reload template entities (Developer Tools → YAML) and point the card at it: `summary_entity: sensor.weather_summary`.

**Note**: template sensors give you a *mechanical* summary — values plugged into a fixed sentence. They won't match the narrative quality of services like Environment Canada or NWS, which hand-write their forecasts. For that level you need an integration that natively exposes the text, or an automation that uses an LLM to turn forecast data into natural prose.

The box stays hidden if the resolved text is empty, `unavailable` or `unknown` — so you can safely leave the fields set even when the sensor isn't producing data.

### Custom sensors

Use `custom_details` to show any entity in the details grid — not just the weather entity's attributes. You can show the entity's state, or a specific attribute of it (for example the sun's `elevation` or `next_dawn`). Each item takes an `entity` and, optionally, an `attribute`, a `name`, an `icon` and `decimals`:

```yaml
custom_details:
  - entity: sensor.outdoor_temperature
  - entity: sun.sun
    attribute: elevation
    name: Sun elevation
    icon: mdi:weather-sunny
    decimals: 1
```

Date/time attributes (like `next_dawn`) are formatted automatically. `decimals` rounds a numeric value to the given number of decimal places — handy for attributes, which Home Assistant can't round on their own. Leave `icon` empty for no icon; when it's omitted a new item starts with a generic weather icon you can change or clear.

By default the custom sensors are shown in a 4‑column grid; set `custom_details_flow: true` for a left‑aligned layout where each cell fits its content. When no `name` is given, the label falls back to the entity name plus the attribute, so two items on the same entity stay distinct. Sensor names appear on tap by default; set `show_sensor_names: true` to show them under each value instead.

---

## Example

```yaml
type: custom:sun-weather-card
entity: weather.home
sun_entity: sun.sun
language: system
time_format: '24'
forecast_type: daily
forecast_layout: graph
color_by_value: true
graph_precip_bars: true
forecast_days: 7
visible_rows: 5
show_forecast_precipitation: true
details:
  - humidity
  - wind_bearing
  - pressure
  - wind_speed
  - sunrise
  - sunset
tap_action:
  action: more-info
```

---

## Notes

- The card uses the modern `weather.get_forecasts` service and falls back to the legacy `forecast` attribute when needed.
- Forecast data is cached for a few minutes to avoid excessive calls.
- All weather icons are original SVGs drawn from scratch — no third‑party assets.

---

## 💬 Discussion

Discussion and support thread on the Home Assistant community forum:
[Sun Weather Card on the HA community](https://community.home-assistant.io/t/sun-weather-card-weather-card-with-sunrise-sunset-arc-bars-or-graph-forecast/1017126)

## ☕ Support

If you enjoy this card and want to say thanks, a coffee is always welcome!

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-korova.sq-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/korova.sq)

## 🃏 My other cards

| Card | Description |
|---|---|
| [🗓 Calendar & Tasks Card](https://github.com/korova-sq/calendar-tasks-card) | Unified agenda — calendar events and todo tasks in one timeline |
| [🕐 World Time Card](https://github.com/korova-sq/world-time-card) | Multiple world clocks with timezone support |

## License

[MIT](LICENSE) © 2026 korova-sq
