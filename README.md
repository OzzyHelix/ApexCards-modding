# Styled ApexCharts Cards for Home Assistant

A small, consistent format for Home Assistant `custom:apexcharts-card` power/energy graphs with:

- Y-axis gridlines/ticks (unlike Mini Graph Card)
- Compact height
- Shared, verbose hover tooltips
- A subtle corner icon (e.g. `⚡` / `∿`) that fades into the background and matches the theme accent color

## Preview

![Styled ApexCharts power graph example](Screenshot_20261225_230800.webp)

## Requirements

- Home Assistant (Lovelace dashboard)
- [`apexcharts-card`](https://github.com/RomRider/apexcharts-card) (Home Assistant Marketplace → Frontend)
- [`card-mod`](https://github.com/thomasloven/lovelace-card-mod) (Home Assistant Marketplace → Frontend) - required for the corner icon styling
  - After installing, hard refresh the browser (Ctrl+F5) / clear cache.

## Example (Power)

```yaml
type: custom:apexcharts-card
card_mod:
  style: |
    ha-card {
      position: relative;
    }
    ha-card::after {
      content: "⚡";
      position: absolute;
      top: 8px;
      right: 12px;
      font-size: 18px;
      line-height: 1;
      z-index: 2;
      pointer-events: none;
      opacity: 0.6;
      color: transparent;
      text-shadow: 0 0 0 var(--accent-color);
    }
header:
  show: true
  title: Power
  show_states: true
  colorize_states: true
graph_span: 72h
update_interval: 0.8s
apex_config:
  chart:
    height: 160
  grid:
    show: true
    strokeDashArray: 4
  tooltip:
    enabled: true
    shared: true
    x:
      show: true
yaxis:
  - min: 0
    decimals: 1
    apex_config:
      tickAmount: 5
      labels:
        show: true
series:
  - entity: sensor.desk_lamp_power
    name: Desk Lamp
    color: '#ce1254'
    type: area
    curve: stepline
    stroke_width: 2
    fill_raw: zero
    opacity: 0.2
  - entity: sensor.ozzy_s_office_ozzy_office_lamp_2_power
    name: Office Lamp 2
    color: '#ce7012'
    type: area
    curve: stepline
    stroke_width: 2
    fill_raw: zero
    opacity: 0.2
```

## Example: Power (compact, 6h)

```yaml
type: custom:apexcharts-card
header:
  show: true
  title: Power
  show_states: true
  colorize_states: true
graph_span: 6h
update_interval: 1s
apex_config:
  chart:
    height: 125
  grid:
    show: true
    strokeDashArray: 4
  tooltip:
    enabled: true
    shared: true
    x:
      show: true
yaxis:
  - min: 0
    decimals: 0
    apex_config:
      tickAmount: 5
      labels:
        show: true
series:
  - entity: sensor.ozzy_pro_power_power
    name: Ozzy Pro
    color: '#ce1254'
    type: area
    curve: stepline
    stroke_width: 2
    fill_raw: zero
    opacity: 0.2
  - entity: sensor.ozzy_server_power_plus_others_power
    name: Server + Others
    color: '#ce7012'
    type: area
    curve: stepline
    stroke_width: 2
    fill_raw: zero
    opacity: 0.2
card_mod:
  style: |
    ha-card {
      position: relative;
    }
    ha-card::after {
      content: "⚡";
      position: absolute;
      top: 8px;
      right: 12px;
      font-size: 18px;
      line-height: 1;
      z-index: 2;
      pointer-events: none;
      opacity: 0.6;
      color: transparent;
      text-shadow: 0 0 0 var(--accent-color);
    }
```

## How to use / customize

1. **Install prerequisites**
   - Install **apexcharts-card** and **card-mod** from the Home Assistant Marketplace (**Home Assistant Marketplace → Frontend**), then hard refresh your browser (Ctrl+F5).

2. **Add the card in Lovelace**
   - Open your dashboard → **Edit dashboard** → **Add card** → **Manual**.
   - Paste one of the example YAML blocks from this README and save.

3. **Replace entities with your own**
   - In each `series:` entry, change `entity:` to your sensor's entity ID.
   - Find entity IDs in **Settings → Devices & services → Entities** or **Developer Tools → States**.
   - Update `name:` to the label you want shown in the legend/tooltip/header.
   - Add or remove `series:` entries to match how many sensors you want to graph.

4. **Adjust the graph to your data**
   - `header.title`: what the card represents (e.g. `Power`, `Voltage`, `Current`).
   - `graph_span`: time window to display (`1h`, `6h`, `24h`, `72h`, etc.).
   - `update_interval`: refresh rate (e.g. `0.8s` or `1s`; use a slower value to reduce load).
   - `apex_config.chart.height`: graph height in pixels (e.g. `125`–`160` for a compact card).
   - `yaxis.min`: set to `0` for power/current; omit for voltage if you want auto-scaling.
   - `yaxis.decimals`: decimal places for Y-axis labels.
   - `yaxis.apex_config.tickAmount`: number of Y-axis ticks/gridlines.

5. **Customize series appearance**
   - `color`: per-series line/fill color.
   - `type`, `curve`, `stroke_width`, `fill_raw`, `opacity`: control the line/fill style. The examples use a stepped area look (`curve: stepline`, `type: area`).

6. **Change the corner icon (optional, requires card-mod)**
   - In `card_mod.style`, change `content: "⚡";` to the symbol you want.
   - Suggested symbols: `⚡` (power), `∿` (AC voltage), `⎓` (DC voltage), `V` (generic).
   - Adjust `opacity: 0.6;` to make the icon more/less subtle.
   - Match your theme accent color:
     - **Emoji** (e.g. `⚡`): use `color: transparent;` and `text-shadow: 0 0 0 var(--accent-color);`
     - **Text symbol** (e.g. `∿`): use `color: var(--accent-color);` (no `text-shadow` needed)
   - If you don't have card-mod, remove the `card_mod:` block and use a title fallback like `title: "⚡ Power"`.

## Format / conventions

### Card structure
- `type: custom:apexcharts-card`
- `card_mod.style`: adds a subtle corner icon (see below)
- `header`: title + current states (`show_states`/`colorize_states`)
- `graph_span`: time window (e.g. `1h`, `72h`)
- `update_interval`: refresh rate (e.g. `0.8s`, `1s`)
- `apex_config`: chart height, gridlines, tooltip behavior
- `yaxis`: bounds/decimals and Y-axis tick configuration
- `series`: one entry per entity (name, color, style)

### Corner icon (card-mod)
The corner icon is rendered via a `ha-card::after` pseudo-element.

Key properties:
- `content: "⚡";` - the symbol to display
- `opacity: 0.6;` - fade into the background (lower = more subtle)
- `color`/`text-shadow` - recolor to match the theme
  - For **emoji** (like ⚡), `color` may not apply; use:
    - `color: transparent;`
    - `text-shadow: 0 0 0 var(--accent-color);`
  - For **text symbols** (like `∿` or `V`), you can usually just use:
    - `color: var(--accent-color);`

Theme variables you can use:
- `var(--accent-color)` (recommended)
- `var(--primary-color)` (alternative, depends on theme)

Suggested symbols:
- Power/general: `⚡` (emoji)
- Voltage (AC): `∿` (U+223F sine wave, text symbol)
- Voltage (DC): `⎓` (U+2393, text symbol)
- Generic: `V`

### Gridlines and Y-axis ticks
Mini Graph Card does **not** support Y-axis gridlines/ticks. ApexCharts does:

```yaml
apex_config:
  grid:
    show: true
    strokeDashArray: 4   # dashed gridlines
yaxis:
  - min: 0               # optional; omit for voltage if you don't want a fixed floor
    decimals: 1
    apex_config:
      tickAmount: 5      # number of Y-axis ticks/gridlines
      labels:
        show: true
```

Adjust `tickAmount` to control how many horizontal gridlines/ticks appear.

### Tooltips (verbose/interactive-ish)
```yaml
apex_config:
  tooltip:
    enabled: true
    shared: true  # show all series values at the same timestamp
    x:
      show: true
```

### Series style
The examples use a stepped power look:
- `type: area`
- `curve: stepline`
- `stroke_width: 2`
- `fill_raw: zero`
- `opacity: 0.2` (area fill)

## Example: Voltage (sine-wave icon, no forced min)

```yaml
type: custom:apexcharts-card
card_mod:
  style: |
    ha-card { position: relative; }
    ha-card::after {
      content: "∿";
      position: absolute;
      top: 8px; right: 12px;
      font-size: 18px; line-height: 1;
      z-index: 2; pointer-events: none;
      color: var(--accent-color);
      opacity: 0.6;
    }
header:
  show: true
  title: Voltage
  show_states: true
  colorize_states: true
graph_span: 1h
update_interval: 0.8s
apex_config:
  chart:
    height: 160
  grid:
    show: true
    strokeDashArray: 4
  tooltip:
    enabled: true
    shared: true
    x:
      show: true
yaxis:
  - decimals: 1
    apex_config:
      tickAmount: 5
      labels:
        show: true
series:
  - entity: sensor.ozzy_pro_power_voltage
    name: Ozzy Pro
    color: '#ce1254'
    type: area
    curve: stepline
    stroke_width: 2
    fill_raw: zero
    opacity: 0.2
  - entity: sensor.ozzy_server_power_plus_others_voltage
    name: Server + Others
    color: '#ce7012'
    type: area
    curve: stepline
    stroke_width: 2
    fill_raw: zero
    opacity: 0.2
```

## Notes / limitations

- **Corner icon requires `card-mod`.** Without it, the simplest fallback is `title: "⚡ Power"` (not in the corner).
- **Emoji recoloring** is inconsistent across browsers/platforms; the `text-shadow` trick is the most reliable for emoji. Text symbols (like `∿`) recolor cleanly with `color`.
- ApexCharts is recommended over Mini Graph Card when you need **Y-axis ticks/gridlines** or richer hover tooltips.
- Keep `update_interval` reasonable (e.g. `1s`–`5s`) to avoid unnecessary load; `0.8s` is very frequent.

## License

This project is licensed under the **GNU General Public License v2.0 (GPL-2.0)**. See [`LICENSE`](LICENSE).
