# Changelog

All notable changes to this project are documented here.
This project adheres to [Semantic Versioning](https://semver.org/).

## [1.16.0]

### Added
- **Forecast text summary** (`summary_entity` + `summary_attribute`) — shows a
  descriptive text summary between the current conditions and the sun arc,
  taken from an entity you choose. Point `summary_entity` at any entity (a
  text sensor, or your `weather.*` entity when it exposes a summary
  attribute); when `summary_attribute` is set the value is read from that
  attribute, otherwise from the entity state. If the resolved text is empty
  or unavailable the box stays hidden. The editor offers a dynamic dropdown
  that lists all the entity's string attributes (filtering out units, names
  and other administrative keys). Thanks @Salman_Banner (HA community).
- **Wind direction arrows in the forecast graph** — when the plotted
  attribute is `wind_speed`, a small compass arrow appears above each value,
  rotated to the day's/hour's wind bearing. Silent fallback if the
  integration doesn't expose `wind_bearing` in its forecast. Thanks
  @Salman_Banner (HA community).
- **New wind detail slots** — the details grid now offers three
  complementary wind entries:
  - `wind_bearing` — direction only, shown as a rotated GPS-style arrow
    (fallback to a compass icon if the bearing isn't numeric).
  - `wind` — speed with a direction arrow, no text (e.g. `6 km/h ↗`).
  - `wind_full` — speed + direction arrow + cardinal label (e.g. `6 km/h ↗ (NE)`).
  All share the same arrow convention as `wind_bearing`, so the four slots
  can be mixed and matched. The existing `wind_speed` slot is unchanged.
- **`precipitation_decimals`** — global option for how many decimals to show
  on precipitation amounts (bars, graph and details). Default `0` (`32 mm`
  instead of `32.11 mm`). Per-attribute override still works via
  `{ attribute: precipitation, decimals: N }` in `details`. Thanks
  @SunnyM-ha (#23).
- **`weather_background_sky`** — when `weather_background` is on, turn off
  just the coloured sky to keep your own background / theme behind the
  weather animations (rain, snow, clouds, stars…). Default `true`
  (unchanged behaviour). Thanks @ChicoPaulo (#24).
- **Softer graph fill** — the area under the graph line now uses a vertical
  gradient that fades out towards the bottom (same look the temperature
  graph already had), instead of a flat fill with a hard edge.

### Fixed
- **Weather animations now cover the full card in `weather_background: full`**
  — in `full` mode, the animated layer (rain, snow, clouds, stars…) was
  still clipped to the header + sun arc area instead of running across the
  whole card. Thanks @ChicoPaulo (#24).
- **pt-PT: `partlycloudy` now reads "Pouco nublado"** instead of the more
  Brazilian-flavoured "Parcialmente nublado", matching the European
  Portuguese term used by IPMA and local weather services. Applies to both
  day and night variants. Thanks @ChicoPaulo (#25).

### Changed
- **Daily graph has 8 px more vertical breathing room** above the plotted
  values, so the new wind direction arrows don't collide with the weather
  icons in the row above.

## [1.15.0]

### Added
- **Dedicated icons and sky for `snowy-rainy` and `lightning-rainy`** — sleet
  and thunderstorm-with-rain now have their own animated icons instead of
  falling back to the plain `snow` and `lightning` ones. Sleet alternates
  snowflakes and falling rain drops; the thunderstorm shows two raindrops
  falling next to the lightning bolt. Sleet also gets its own in-between sky
  background (between snow and rain) with a mix of snowflakes and drops in
  the animated weather background. Requested by @rw39752178 (#22).

### Fixed
- The card no longer floods the Home Assistant log with
  `weather.get_forecasts` errors at startup. The `hass` setter was firing a
  fresh service call on every state-change burst while the weather
  integration was still loading, launching hundreds of parallel calls that
  all failed. The card now skips the call while the weather entity is
  missing / `unavailable` / `unknown`, and uses an in-flight lock to prevent
  concurrent calls. Reported and verified by @Thomptronics (#21).

## [1.14.1]

### Fixed
- Improved text and control readability over weather backgrounds, especially in
  `full` mode: sun arc, horizon line and countdown are now light on dark skies,
  detail icons and inactive attribute chips get proper contrast, and a subtle
  text shadow is added over the sky area. Thanks @Barma-lej (#20).

## [1.14.0]

### Added
- **Dynamic weather background** (`weather_background`) — an optional sky-like
  background generated from the current weather condition and the sun position
  (day / night / golden hour), that dissolves softly into the card with a smooth
  (eased) fade — no hard edge. Pick how far it extends from the editor: `header`,
  `header_arc` (header + sun arc/bar) or `full` (whole card). Default is off
  (`none`). The text colour switches automatically on dark skies, and a
  `weather_background_inset` option adds a transparent margin for neumorphic /
  inset themes.
- **Weather animations** (`weather_background_animated`, off by default) — when
  the background is on, an optional subtle animation layer matched to the
  condition: falling rain, snow, drifting clouds and fog, twinkling stars at
  night, a soft sun glow by day and a lightning flash. Confined to the sky
  region (never over the data) and automatically disabled when the system
  requests reduced motion.
- **Russian (ru) translation** — card and editor fully translated to Russian.
  Thanks @Barma-lej for the contribution (#17, #18).
- **Slovak (sk) translation** — card and editor fully translated to Slovak.
  Thanks @Havinko1991 for the contribution (#16).

### Fixed
- Forecast attribute chips no longer open the Home Assistant more-info dialog
  when tapped. Thanks @Barma-lej (#18).
- Daily forecast day labels (and today's high/low and precipitation) were off by
  one in time zones west of UTC when the integration stamps each day at midnight
  UTC (e.g. Open-Meteo). Daily entries are now read as a local calendar date, so
  the weekday is correct in every time zone. Hourly forecasts are unchanged.
  Thanks @iHateStupidPeople (#19).

## [1.13.0]

### Added
- **Portuguese (Portugal) translation** — card and editor fully translated to
  pt-PT. Thanks @ChicoPaulo for the request and the translations (#15).

### Fixed
- The combined `wind` detail slot (speed + direction) now honours the per-item
  `decimals` setting for the wind speed, consistent with the standalone
  `wind_speed` attribute (#15).

## [1.12.1]

### Changed
- Documentation only: refreshed the README screenshots (now showing the compact
  layout and the arc/bar sun display) and simplified the HACS install steps now
  that the card is in the default HACS store. The screenshot images use absolute
  URLs so they render inside HACS. No functional changes to the card itself.

## [1.12.0]

### Added
- **Choose which forecast attribute to plot** (`forecast_attribute`, #7) — the
  daily/hourly forecast can now show any supported attribute (temperature,
  apparent temperature, dew point, humidity, pressure, wind speed, cloud
  coverage, UV index, precipitation, precipitation probability) on **both** the
  bars and the line graph, not just temperature.
- **In-card attribute selector** — optionally let viewers switch attribute
  straight from the card (`show_forecast_attribute_toggle`), as a dropdown
  (default) or chips (`forecast_attribute_toggle_style`). `forecast_attributes`
  curates which attributes are offered; the default one is always included.
- **Compact and None forecast layouts** (`forecast_layout`) — `compact` is a
  slim horizontal strip (day, icon, max/min) that takes minimal vertical space;
  `none` hides the bars/graph while keeping the day row (e.g. to show just the
  week ahead). They join the existing `bars` and `graph`.
- **Dynamic colouring for bars and graph** (`color_by_value`, on by default) —
  one toggle colours both the bars and the graph by value: a cold→warm gradient
  for temperature (and apparent temperature / dew point), the WHO colour scale
  for UV index, and a flat accent colour for every other attribute. Turn it off
  for flat accent-coloured bars and graph.
- **Card background** — new Background section in the editor: `background_css`
  sets a solid colour or CSS gradient behind the card, and `light_text` switches
  all text to a light colour for dark backgrounds.

### Changed
- `graph_color_by_temp` is superseded by `color_by_value` (which now covers both
  bars and graph). Existing configs keep working — the old key is still honoured.

## [1.11.1]

### Security
- Values coming from Home Assistant entity states — custom sensor states and
  attributes, units of measurement, friendly names and the wind-direction
  string — are now HTML-escaped before being inserted into the card. This
  prevents markup carried by an entity's value (feed titles, calendar
  summaries, messages, cloud-API strings) from being injected into the
  dashboard of anyone who opens it. Thanks to @frenck for the report.

### Added
- **Swedish (sv) translation** — card and editor fully translated to Swedish.
  Thanks @lassemanjansson-web for the contribution.

## [1.11.0]

### Added
- **Wind slot** — new `wind` item for the `details` list: shows wind speed and
  direction combined in a single cell (e.g. `6 km/h (E)`). A convenient
  replacement for separate `wind_speed` and `wind_bearing` entries when
  screen space is tight. Requested by Dave (HA community forum).
- **Decimal rounding for detail attributes** — each item in the `details` list
  can now be written as `{attribute: humidity, decimals: 2}` to round that
  attribute's value to the given number of decimal places. The visual editor
  shows expandable cards with a decimals field for each numeric attribute;
  non-numeric items (sunrise, sunset, wind direction) appear as plain rows.
  Requested by Dave (HA community forum).

### Fixed
- Current-condition label now uses the day/night-corrected condition instead of
  the raw state from the weather integration. Integrations that still report
  `clear-night` after sunrise (before their next update cycle) no longer show
  the wrong condition text. Thanks @MisteurZZ (#13).
- `partlycloudy-night` translation was missing from all six languages — it is
  now correctly translated everywhere.

### Changed
- Details editor: items now display as expandable cards with a decimals field;
  each card has up/down arrows and a trash button to reorder and remove.
- Custom sensors editor: up/down arrows and a trash button added — consistent
  with the detail attributes editor.

## [1.10.0]

### Added
- **Moon travels the arc at night** — the moon now moves along the arc (and
  bar) from sunset to sunrise through the night, instead of staying parked at
  one end. Thanks @PhilM4350 for spotting the discrepancy.
- **Outdoor temperature sensor** (`current_temp_entity`) — point the card at
  any sensor to use its reading as the current temperature, instead of the one
  reported by the weather service. Useful when your local thermometer is more
  accurate than the weather integration.
- **Configurable decimal places** — two new options:
  - `current_temp_decimals` (default `1`) — decimal places for the large
    current-temperature number.
  - `forecast_temp_decimals` (default `0`) — decimal places for forecast
    temperatures (max/min labels and graph values).

## [1.9.1]

### Added
- **Polish (pl) translation** — card and editor fully translated to Polish.
  Thanks @EasYPLL for the contribution.

### Changed
- All translations are now grouped at the top of the file and centralised
  (`SUPPORTED_LANGS`), so adding a language only means editing the translation
  blocks — no other code changes. See `CONTRIBUTING.md`.

## [1.9.0]

### Added
- **Sun display style** — new `sun_style` option: show the sunrise/sunset as
  a curved **arc** (default), a flat **bar**, or **none**. Replaces the old
  `show_arc` toggle, which still works for backward compatibility
  (`show_arc: false` behaves like `sun_style: none`).
- **Sunrise/sunset countdown** — new `show_sun_countdown` option (default
  off): shows a "sunset in …" / "sunrise in …" countdown next to the arc/bar.
  Requested by JourMic.

### Changed
- Temperature colour scale now extends below −10 °C (down to −30 °C) with
  darker shades of blue, so hard-frost days are distinguishable. Temperatures
  from −10 °C up are unchanged. Requested by @JourMic.
- Editor: the two precipitation toggles are now grouped together.

## [1.8.0]

### Performance
- The card no longer rebuilds icons, details, bars, hourly and graph on every
  Home Assistant state change — each part redraws only when the data it shows
  actually changes. This also stops the weather-icon animations from
  restarting on unrelated updates.
- Graph width is read via a `ResizeObserver` instead of measuring on every
  render (no more per-tick layout reflow).
- The clock runs on its own timer, so the time stays accurate even when
  Home Assistant is idle.

### Added (opt-in, off by default)
- **Band fill** — with `graph_color_by_temp` enabled, the area between the
  max and min lines is filled with the temperature gradient.
- **`graph_precip_bars`** — in the graph layout, show precipitation as scaled
  bars instead of plain text labels.

### Changed
- Temperature colour scale now extends above 35 °C (up to 40 °C), so very hot
  days are distinguishable instead of all showing the same red. Temperatures
  up to 35 °C are unchanged.
- The partly-cloudy sun icon now has a full set of rays, so its rotation looks
  consistent instead of showing a gap.

### Fixed
- Graph now fills the full width when the weather entity provides fewer days
  than `visible_rows` (previously it stopped partway).
- Main current-conditions icon now shows a moon (or moon + cloud) at night
  when the integration reports `sunny`/`partlycloudy` after dark, instead of
  a daytime sun (#10).

### Thanks
- @fab301s — performance work and graph visuals (#9).
- @JourMic — night icon report (#10).

## [1.7.0]

### Added (opt-in, off by default)
- **`graph_color_by_temp`** — in the graph layout, colour the temperature
  lines by value, using the same scale as the bar layout (#7).

### Fixed
- Bar layout: the rain amount now sits under the max temperature instead of
  beside it, so the bars keep a uniform width across all days (#6).

### Thanks
- @fab301s (#6, #7).

## [1.6.1]

### Fixed
- Custom sensor date/time values now follow the card's `time_format`
  (12h/24h) like the rest of the card.
- Hourly forecast: night hours with a partly-cloudy condition now show a
  moon icon instead of the daytime sun (#5).

### Thanks
- @JourMic (#5), dynasticorpheus (HA community forum).
