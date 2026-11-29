# Rusty Watch project format — v1

A project is a directory:

```
my-watchface/
├── project.json
└── assets/
    ├── icon.png
    ├── fonts/                 # optional, only when a widget uses a custom font
    │   └── Inter-Regular.ttf
    ├── images/                # optional, IMAGES artwork resized to the widget frame
    │   └── <widget-id>/
    │       └── chart.png
    ├── hands/                 # optional, analog hand-set files
    │   └── Classic/...
    └── status/                # optional, STATUS icon packs (four PNGs each)
        └── Classic/
            ├── alarm.png
            ├── dnd.png
            ├── bluetooth.png
            └── lock.png
```

`project.json` uses `schemaVersion = 1`:

| Field | Description |
|---|---|
| `metadata.name` | watchface name (`appName`) |
| `metadata.appId` | mini-program id |
| `metadata.author`, `version`, `description` | manifest metadata |
| `device` | `active-2-round` (the only supported profile) |
| `widgets[]` | widgets in layer order (the `z` field is kept in sync) |
| `assets[]` | files under `assets/`; roles: `icon`, `font`, `image`, `hand`, `status_icon`, `weather_icon`, `other` |
| `customCode` | optional raw JavaScript injected into the generated `index.js` |
| `measurementSystem` | `watch` (default — read from the watch with `hmSetting.getMileageUnit()`), `metric`, or `imperial`; copied from app settings when a project is opened |
| `firstDayOfWeek` | `monday` (default — Monday = 1 … Sunday = 7) or `sunday` (Sunday = 1 …); controls the numeric weekday field in preview and generated JS |

Widget fields:

| Field | Description |
|---|---|
| `id`, `name` | identifier and name in the layer tree |
| `kind` | `text`, `image` (legacy, not addable), `images`, `time_text`, `date_text`, `weekday_number_text`, `week_number_text`, `day_of_year_text`, `lunar_date_text`, `festival_text`, `world_clock_text`, `step_text`, `distance_text`, `heart_rate_text`, `heart_rate_min_text`, `heart_rate_max_text`, `heart_rate_avg_text`, `stress_text`, `pai_text`, `pai_prepai_text`, `skin_temp_text`, `sleep_text`, `sleep_score_text`, `sleep_deep_text`, `sleep_light_text`, `sleep_rem_text`, `sleep_wake_text`, `sleep_start_text`, `sleep_end_text`, `calorie_text`, `spo2_text`, `spo2_hour_avg_text`, `battery_text`, `step_target_text`, `calorie_target_text`, `stand_target_text`, `fat_burning_target_text`, `stand_text`, `fat_burning_text`, `pai_weekly_text`, `sleep_target_text`, `weather_condition_text`, `weather_city_text`, `weather_current_text`, `weather_high_text`, `weather_low_text`, `sunrise_text`, `sunset_text`, `sun_current_text`, `weather_icon`, `status_icon`, `analog_time`, `arc_progress`, `bar_progress`, `shortcut` |
| `x`, `y`, `w`, `h`, `z` | geometry in the 466 × 466 space |
| `text`, `textSize`, `color` | text properties (`color` is `0xAARRGGBB`). For `kind: "text"` the text is static in generated JS. For `step_text` / `distance_text` it is only the PC placeholder (`"0"`, `"0.00 km"` / `"0.00 mi"`). For `weather_current_text` the value comes from the firmware via `hmUI.widget.TEXT_FONT` with `type: hmUI.data_type.WEATHER_CURRENT`; the project text is a preview-only fallback and is **not exported** |
| `font` | filename from `%APPDATA%/RustyWatch/Fonts` (e.g. `Inter-Regular.ttf`); absent means the watch system font. A copy is written to `assets/fonts/` and registered as a `font` asset |
| `src` | file under `assets/` for images. For `images` it is `images/<widget-id>/<file>`, physically resized to `w × h` by `image_fit` |
| `imageFit` | `images` only: `contain` (default), `cover`, or `stretch`. With `autoScale: true` (red frame) `rw_set_widget` forces `stretch`; `rw_set_widget_image` fits the frame to the natural image size and clears `autoScale` |
| `handSet`, `hourSrc`, `minuteSrc`, `secondSrc`, `capSrc` | `analog_time` only: set id and paths relative to `assets/`. `w`/`h` are the real hand size (initial size from the PNGs; resizing keeps them square), rotation pivot is `(w/2, h/2)`. Any `*_src` may be `null` — that hand is hidden and omitted from JS and ZIP |
| `statusIconSet`, `statusType` | `status_icon` only: pack name from `%APPDATA%/RustyWatch/Status` plus `alarm`, `dnd`, `bluetooth`, or `lock`. `src` points to `status/<pack>/<status>.png`; PNGs are physically resized to `w × h` (IMG does not scale at runtime) |
| `dataSource` | `time`, `date`, `week_day_number`, `week_number`, `day_of_year`, `lunar_date`, `festival`, `world_clock`, `battery`, `step`, `distance`, `heart_rate`, `heart_rate_min`, `heart_rate_max`, `heart_rate_avg`, `stress`, `pai`, `pai_prepai`, `skin_temp`, `sleep`, `sleep_score`, `sleep_deep`, `sleep_light`, `sleep_rem`, `sleep_wake`, `sleep_start`, `sleep_end`, `calorie`, `spo2`, `spo2_hour_avg`, `step_target`, `calorie_target`, `stand_target`, `fat_burning_target`, `stand`, `fat_burning`, `pai_weekly`, `sleep_target`, `weather_condition`, `weather_city`, `weather_current`, `weather_high`, `weather_low`, `sunrise`, `sunset`, `sun_current`, `weather_icon`. `lunar_date`/`festival` read `hmSensor.id.TIME`; `world_clock` reads `hmSensor.id.WORLD_CLOCK`; the weekday number, ISO week and day of year are computed by shared Rust/JS logic. `weather_current` has no sensor |
| `align` | `left`, `center`, `right` (horizontal) |
| `vAlign` | `top`, `center` (default), `bottom` — mapped to `align_v` |
| `showLevel` | `normal`, `aod`, `edit`, `always` |
| `autoScale` | editor only: resizing the frame scales `textSize` (default `false`) |
| `textStyle` | `ellipsis` (default), `none` (scroll), `wrap` — mapped to `text_style` |
| `visible` | `true` (default, including older projects without the field) or `false`. Hidden layers stay in the project and the Layers panel but are skipped in preview and generated JS |
| `measurementSystem` | `distance_text` only: `watch`, `metric`, `imperial`, or `null` = use the project default |
| `showUnit` | health/goal widgets with a unit: `true` (default) shows `bpm`, `°C`, `kcal`, `%`, `h`, `min`; `false` shows only the number. Older projects without the field keep units |
| `alpha` | widget opacity `0`–`255` (default `255`); values below 255 are emitted as `alpha:` in JS and used in preview |
| `weatherIconSet` | `weather-icon` only: pack name from `%APPDATA%\RustyWatch\Weather` (built-in default `system-like`, plus `Not Something`, plus user packs). All 29 icons are physically resized to `w × h` when the frame changes |
| `weatherDayOffset` | `0`…`4` for forecast-backed weather fields; day `0` is today (current weather), `1`…`4` are daily forecast |
| `timeFormat` | pattern: `time_text` uses `HH/H`, `hh/h`, `MM/M`, `SS/S`, `A/a`; `date_text` uses `D/d`, `DD/dd`, `M/m`, `MM/mm`, `MMM/mmm`, `MMMM/mmmm`, `DDD/ddd`, `DDDD/dddd`, `YY/YYYY`. Letter case controls name case; five or six repeats produce UPPERCASE. `\` escapes the next character. Default date pattern: `MMM D` |

The date pattern is shared by preview (`rw_format_date`) and generated JS
(`date_format::js_expression_localized`). Month and weekday names come from the `L` object
selected at runtime from `hmSetting.getLanguage()` (`L.months`, `L.monthsFull`, `L.days`,
`L.daysFull`), so one ZIP works in several languages. Weekday index is Sunday = 0, matching
the generated Sakamoto algorithm (no `Date` API).

## Sensor-backed widgets

- **Steps** use `hmSensor.createSensor(hmSensor.id.STEP)`, read `.current`, refresh on
  `hmSensor.event.CHANGE` and on the clock tick, and remove the listener in `onDestroy`.
  Sensor creation is wrapped in `try/catch`; a missing sensor leaves the initial `"0"`.
- **Distance** reads `hmSensor.id.DISTANCE` in **metres**, converts to km (`/ 1000`) or miles
  (`/ 1609.344`) with two decimals. Default mode is `watch`: the generated JS calls
  `hmSetting.getMileageUnit()` once at startup. `metric` and `imperial` are explicit overrides.
- **Health** widgets read classic sensors: `HEART.last` (bpm, `LAST` event), `STRESS.current`
  (0–100), `PAI.dailypai`, `BODY_TEMP.current` (°C, one decimal), `SLEEP.getTotalTime()`
  (`H:MM`), `CALORIE.current` (kcal), `SPO2.current` (%), `STAND.current` (hours),
  `FAT_BURRING.current` (minutes), `PAI.totalpai`. `STAND` and `FAT_BURRING` may be unavailable
  on Active 2; the initial text is kept in that case. HRV has no watchface sensor and Readiness
  is only available as `hmUI.data_type.READINESS`, so neither is offered. `heart-min/max/avg`
  are computed locally from positive values in `HEART.today`. `pai-prepai` sums `PAI.dailypai`
  and `prepai0…5`. `spo2-hour-avg` reads `SPO2.hourAvgofDay[hour]` from the TIME sensor.
  A shared `healthTick` and one lazy getter per sensor are generated; all listeners are
  removed in `onDestroy`.
- **Sleep** widgets read `SLEEP.getBasicInfo()`, `getSleepStageData()` +
  `getSleepStageModel()` (DEEP/LIGHT/REM/WAKE) and `getTotalTime()`. Stage widgets have a
  `sleepStageMode` setting (minutes or percentage of total sleep).
- **Goals** read `.target` from STEP, CALORIE, STAND and FAT_BURRING sensors. A shared
  `targetTick` refreshes them on `CHANGE` and on the clock tick.
- **System**: `battery` reads `BATTERY.current` (`CHANGE` event). The four `status-*` widgets
  are `hmUI.widget.IMG_STATUS` with `hmUI.system_status.CLOCK/DISTURB/DISCONNECT/LOCK`;
  the OS toggles their visibility, so no sensor, timer or listener is generated.

## Progress widgets

`arc_progress` and `bar_progress` share one `progress` settings object: source, line thickness,
track and fill colours, track toggle, rounded ends, and (for arcs) start/end angles. Arcs use
one SIZE slider (square); bars have separate width and height fields down to `1 × 1` px
(`FrameInput.min_size = 1`). Fill is always continuous; legacy `segments`/`gap` are ignored.
Generated JS creates `hmUI.widget.ARC_PROGRESS` (track + fill) or `hmUI.widget.FILL_RECT`
(with `radius`) for bars, updated through `setProperty(hmUI.prop.MORE, …)` from `progressTick`.
All coordinates in that call are **frame literals** — bare `x`/`y`/`w`/`h` identifiers caused a
`ReferenceError` and left bars empty. New arcs default to `0…360` degrees; the WinUI preview
draws that as an `EllipseGeometry`. Thick arcs may extend outside the widget frame; the
renderer uses `arc_draw_margin()`. Live preview reads Custom Data (battery defaults to 73%),
while generated `preview.png`/`preview.gif` stay deterministic.

## Shortcut zones

The `shortcut` widget is an invisible touch zone. Generated JS creates `hmUI.widget.IMG_CLICK`
with **`src: ""`** and `type: hmUI.data_type.<TARGET>` chosen in the inspector. **No PNG is
added to the ZIP** — a bundled 1×1 transparent PNG was rejected by QR installs and `zeus
install`. No sensor, timer or listener is generated. In the editor the zone is drawn with a
`#7DE2D1` diagonal hatch and `Assets/Icons/click-zone.png`; the branded first GIF frame stays
clean and the second (first raw) frame gets the hatch overlay. All shortcut widgets are
**created last** in generated JS so no other widget can swallow their taps; layer order only
sorts shortcuts relative to each other.

## Weather

Day `0` (today) reads the **current** condition from the `curAirIconIndex` property of the
`hmSensor.id.WEATHER` instance (`_currentWeatherCode()`). Night codes `26/27/28` are derived
locally from TIME and `tideData` (`_wxNightCode()`). The visible `weather-icon` stays a plain
`IMG` and receives `setProperty(hmUI.prop.SRC, …)` with that code (`_lastWeatherIcon` avoids
smudging soft edges). Days `1`…`4` keep reading `forecastData.data[i].index`. Every code goes
through `_weatherIndex()` (invalid → `25`/"Unknown"), never through `| 0`. If `curAirIconIndex`
is unavailable (for example in the simulator), `_fallbackTodayCode()` uses today's forecast
with the same night mapping. `weather-city` reads `cityName`; high/low and sunrise/sunset are
whole-day forecast values. All reads are wrapped in `try/catch` and refreshed on tick and
`resume_call`. `sleep-target` reads `hmSetting.getSleepTarget()` in minutes.

The live preview uses `rw_format_weather_field`: by default cloudy Warsaw (index `0`, `22°`/
`16°`, sunrise `05:13`, sunset `20:40`). Custom Data keys `city`, `index`, `high`, `low`,
`sunrise`, `sunset` override only fields that are present. `sunrise`/`sunset` are validated
`HH:MM` strings; older `sunriseHour`/`sunriseMinute`/`sunsetHour`/`sunsetMinute` keys are still
accepted. These values never reach the export.

The weather icon has no text — `weather_text("weather-icon")` returns an empty string.
Switching packs is instant: the editor decodes only the visible icon from
`%APPDATA%\RustyWatch\Weather` (`RefreshWeatherIconPreview`), while copying and resizing all
29 files runs in the background (`rw_set_weather_pack`, cancellation + version counter).
`attach_to_project` already scales every icon once.

Bundled packs: **`system-like`** (default, vector reconstructions of the 29 ZeppOS system
weather icons) and **`Not Something`** (circle-based reconstructions). Both are 512 × 512 PNGs,
centred in the file, with transparent RGB set to `(0,0,0)`; see `Assets/Weather/CREDITS.md`.
ZeppOS does not load SVG in watchfaces, so only PNGs are shipped. Any valid directory in
`%APPDATA%\RustyWatch\Weather` is listed and selectable; validity means all 29 files
`w00.png`…`w28.png` with the same square size. A missing `preview.png` is generated on the
next list call. The icon inspector has a **24…256 px SIZE slider** — the frame stays square
and centred, and resizing re-scales all 29 icons of the selected pack from the store originals.
The preview never substitutes an icon from another pack: a missing file yields an empty frame.

## Live preview and predefined data

The editor shows predefined data by default. Time and date use the fixed moment
`DEFAULT_PREVIEW_DATETIME` = **31 July 2022, 21:37:40** (the same frame as `preview.png` and
the GIF), exposed through `rw_preview_default_datetime`; Custom Data overrides individual
components. **Live preview** (`liveTimeDateEnabled` in `settings.json`) replaces **only**
TIME, DATE and derived fields (weekday number, ISO week, day of year, world clock) with the
real system time. Weather, battery, steps, heart rate, goals, health and status icons keep
using predefined data. The legacy `customPreviewDataEnabled` key is no longer used.

## Export mapping

`.rwf` → files in `.zip`:

| Source | Result |
|---|---|
| `metadata`, `device` | `app.json`: flat v2 manifest (no `targets`), `defaultLanguage: "en-US"`, `runtime.apiVersion` 1.0.0/1.0.1, no `runtime.type`, all eight Active 2 `deviceSource` values (8913152/8913153/8913155/8913159/10092800/10092801/10092803/10092807), `designWidth: 466`, `editable: 0`, `lockscreen: 0`, `hightCost: 0`, `packageInfo.zpm: 2.8.2`, `app.icon = Preview.png` |
| fixed template | `app.js` |
| `widgets[]` (only `visible: true`), `customCode` | `watchface/index.js` — classic API (`hmUI.createWidget`, `hmSensor`, `timer`, `WatchFace({...})`); geometry, `text_size`, `text_style` and `font` come directly from the project |
| `assets/*` | flat `assets/*` with deterministic hashed names (`hand_<hash>.png`, `fonts/font_<hash>.ttf`, `status_<hash>.png`, `img_<hash>.png`, `weather_<hash>.png`; `icon.png` keeps its name). `export_paths.rs` guarantees that `src:` in JS points to the same files. There is no background asset. `Preview.png` is a 314 × 314 RGBA round-masked rescale of the branded preview |

The Export button renders the branded `preview.png` and the 8-frame looping `preview.gif`
(Rust, `crates/rusty-core/src/preview.rs`), writes the ZIP immediately, then opens an in-app
dialog with the round-cropped GIF, project details and a **QR code** button. Both preview files
stay in the project folder and are not packaged. The ZIP is written next to `project.json`;
its filename comes from `metadata.name` (`My Watchface` → `My.Watchface.zip`).

Display levels map to ZeppOS constants (`ONLY_NORMAL`, `ONAL_AOD`, `ONLY_EDIT`), but
**export always emits `ONLY_NORMAL`** — `ONAL_AOD` caused an opaque AOD overlay on real
firmware. AOD is driven by `WIDGET_DELEGATE` and `hmSetting.getScreenType()`.

`analog_time` generates four `IMG` widgets (`hour`, `minute`, `second`, `cap`) sharing the same
frame; each uses a full-screen texture with `pos_x`/`pos_y` and pivot `(233, 233)`, and is
rotated through `setProperty(hmUI.prop.MORE, { angle })` from the shared tick. Hour =
`(h % 12) * 30 + m * 0.5`, minute = `m * 6 + s * 0.1`, second = `s * 6`. Hidden hands emit
`null`. Hand PNGs are kept smaller than the screen.

There is no background layer or `bg.png`: generated JS starts with
`hmUI.widget.FILL_RECT(0, 0, 466, 466, 0xFF000000)`.

`watchface/index.js` detects the UI language at runtime via
`DeviceRuntimeCore.HmUtils.getLanguage()` with a guarded `hmSetting.getLanguage()` fallback.
Language is not stored in `project.json` or `app.json`, so one ZIP works in multiple
languages. The editor has a separate **preview language** setting (`watchfacePreviewLanguage`
in `settings.json`: `pl`/`en`, default `en`) passed to `rw_format_time`, `rw_month_name` and
the generated preview frames.

`deviceSource` is a profile constant in `rusty-core/src/model.rs`. `defaultLanguage` is
required by the `app.json` schema. A v3/`targets` manifest is created only inside the emulator
workspace by `prepare_emulator_workspace`; the watch package is flat v2. API version 1.0.0/
1.0.1 is required because classic `hmUI` is unavailable with API 3.x. No `runtime.type`
(`2` = `.bin` bytecode) is emitted. The simulator needs the user-installed *Active 2 v1.1.0*
image and the target name `Amazfit Active 2 NFC (Round)`. No glyph warm-up widgets are used.
The editor preview loads the exact TTF from `<exe>/FontCache` via `ms-appx:///` because WinUI 3
cannot read fonts directly from `%APPDATA%`.
