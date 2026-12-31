> [!WARNING]
> ## Archived
>
> After the latest updates to the Apex Charts Card, I have decided to archive this fork of the Mini Graph Card
>
> All the features I needed are now awailable in the Apex Charts Card, so I have switched to that. Maintaining this fork is no longer
> something I will use resources for. 


> [!WARNING]
> ## This is an experimental fork
>
> This branch is **not** the official [kalkih/mini-graph-card](https://github.com/kalkih/mini-graph-card).
> It is a fast-moving personal fork used to try out new features and fixes, and
> it is released early and often. Expect breaking changes, expect things to be
> broken for a while, and expect options to change name or behaviour between
> releases. Breaking changes are noted in the release notes.
>
> It tracks the upstream `dev` branch, and the goal is for the work here to end
> up upstream: everything is written to be merged back, and PRs are opened for
> the parts that are ready. If you want something stable, install the official
> card instead.

# Lovelace Mini Graph Card
A minimalistic and customizable graph card for [Home Assistant](https://github.com/home-assistant/home-assistant) Lovelace UI.

The card works with entities from within the **sensor** & **binary_sensor** domain and displays the sensors current state as well as a line graph representation of the history.

![Preview](https://user-images.githubusercontent.com/457678/52977264-edf34980-33cc-11e9-903b-cee43b307ed8.png)

## What this fork changes

Everything below is on top of upstream `dev`, which itself carries a lot that
has not been released - the last stable upstream release is v0.13.0.

### New options

| Option | What it does |
|--------|--------------|
| [`statistics`](#statistics) | Read a series from Home Assistant's statistics instead of raw history. Pre-aggregated server side, so a long graph fetches orders of magnitude fewer points and gets much faster to load. Also adds the `change` type and a `year` period, and picks a type the entity actually has. ([upstream PR #1423](https://github.com/kalkih/mini-graph-card/pull/1423)) |
| [`align_state`](#card-size) corners | `top-left`, `top-right`, `bottom-left`, `bottom-right` pin the current state to a corner, out of the flow, so it takes no row of its own and the graph gets the space. ([upstream #1153](https://github.com/kalkih/mini-graph-card/issues/1153)) |
| `font_size_state` | Size the current state on its own, without scaling extrema and axis labels along with it. ([upstream #752](https://github.com/kalkih/mini-graph-card/issues/752)) |
| [`graph_height`](#card-size) | Size the graph independently of the card. A graph is anchored to the bottom, so a percentage decides how much of the card's own chrome it sits behind - `100%` puts it behind everything, as a backdrop. |
| [`hold_action`](#tapping--holding) | Hold a card for half a second to act on it, the way stock Home Assistant cards behave. |
| [`density`](#density) | A card too short to afford its padding spends less of it, so a 2-row card is a graph rather than a stack of margins. ([upstream #1153](https://github.com/kalkih/mini-graph-card/issues/1153)) |
| `font_size_secondary` / `_legend` / `_extrema` / `_labels` | Size each part of the card on its own, instead of everything but the header and the state scaling off one number. |
| [`grid_x` / `grid_y`](#grid-lines) | Grid lines, with labels. Vertical ones land on real midnights and whole hours, horizontal ones on round values, and both thin out on a small card. ([upstream #837](https://github.com/kalkih/mini-graph-card/issues/837), [#739](https://github.com/kalkih/mini-graph-card/issues/739), and where [#1179](https://github.com/kalkih/mini-graph-card/pull/1179) was heading) |
| [`hover_mode`](#hovering) | Hover anywhere in the graph to read the nearest value, instead of having to hit a point a few pixels wide. Works with several entities & on a touch screen. ([upstream #1357](https://github.com/kalkih/mini-graph-card/issues/1357)) |
| [`show.state: overall`](#overall-value) | One value for the whole period instead of the current state, like upstream's - except that `avg` is weighted by time, so a burst of reports does not outweigh a quiet day. |
| [`graph: range`](#range-bars) | Draw each period as a bar from a low to a high value, with a marker between: a temperature's daily spread, a heart rate from its daily min to max, a blood pressure from diastolic to systolic. Low, high & marker can each come from another entity. |
| [`trend`](#trend) | A moving-average trend line behind an entity's line - centred, so it does not lag the readings - and the slope of the period under its state: `↘ -0,3 kg/week`. |
| [`format`](#duration-format) | Write a value as `[h:]mm:ss` rather than as a number, converted from whatever unit the entity reports it in - 9.11 minutes is a time, and `9:07` is how a time reads. |

### The card sizes itself

The card implements `getGridOptions()`, so Home Assistant lays it out from
`height` and whatever else it shows, and it fills the cell it is given instead
of leaving dead space. A graph is redrawn for the size it really got, so a
`viewBox` matches its element 1:1 and nothing is scaled. `getCardSize()`
counts the same height instead of returning a fixed `3`.

In practice: no more `grid_options` and `card_mod` heights to make cards line
up. See [Card size](#card-size). ([upstream #1111](https://github.com/kalkih/mini-graph-card/issues/1111),
and where [#1155](https://github.com/kalkih/mini-graph-card/pull/1155) /
[#1199](https://github.com/kalkih/mini-graph-card/pull/1199) were heading)

### A visual editor

The card has a configuration UI, so it can be added and set up from the
dashboard editor without writing any yaml. It is
[upstream PR #1128](https://github.com/kalkih/mini-graph-card/pull/1128) by
[@selvalt7](https://github.com/selvalt7), plus this fork's own options and the
fixes below. See [Visual editor](#visual-editor).

### Fixes

- `aggregate_func: median` sorted the items rather than their states, so every
  comparison was `NaN` and the list was never sorted: it returned the middle
  value **in time order**. Broken since v0.11.0.
- A graph drew readings from before the entity had any: buckets before the
  first reading were filled from the first *future* value, so an entity created
  two hours ago filled a 24-hour graph with a flat line at a value that did not
  exist yet. A graph now starts where its data does. A gap *inside* a graph is
  still a flat line - Home Assistant holds a state until the next one arrives,
  so "nothing was reported" and "nothing changed" are the same thing to the
  recorder, and a flat line is the more truthful of the available lies.
  ([upstream #414](https://github.com/kalkih/mini-graph-card/issues/414))
- `smoothing` did not just curve the line, it replaced the data: every point
  became the midpoint of itself and the one before - position **and value** -
  and the line was drawn through those midpoints, using the measurements only
  as control points. So the line never touched a measured value, the newest
  point was never drawn, and a hover label or `show: state: last` read the mean
  of two buckets while naming one of them. At a point per minute that is
  invisible; at a point per day every number on the card is wrong. The line is
  now a spline **through** the measurements, damped so a curve cannot bulge
  past a value that was never measured.
- A bar for a value below the baseline grew up from the bottom edge, so with
  an axis from -10 to 10 a -5 read like a small positive bar. Bars now grow
  down from the `baseline` for values below it.
- Binary sensors were smoothed although the default said they should not be:
  the card-wide `smoothing: true` default always won over the per-entity one.
- The history cache was appended to for ever and never re-read, so a recorder
  that was purged, restored or corrected showed through until the card's config
  changed. A window is now refetched whole once it is older than `hours_to_show`
  or a day, whichever is shorter, and a record written by a clock ahead of this
  one - which freezes a graph by pushing the next fetch's start past its end -
  is discarded. See [Caching](#caching).
  ([upstream #933](https://github.com/kalkih/mini-graph-card/issues/933),
  [#944](https://github.com/kalkih/mini-graph-card/issues/944),
  [#992](https://github.com/kalkih/mini-graph-card/issues/992))
- The history cache blocked the first render of **every** dashboard, whether or
  not a card was on it: the startup purge decompressed each record in turn to
  read two numbers, before anything was drawn. It now reads metadata stored
  beside the payload, and waits for the browser to be idle. Measured over 315
  records: 361ms → 1ms. The `compress` option is gone: it never worked (the
  code read an option name nothing assigned), and measuring it showed why it
  should not be revived - compressing a 16k-row payload costs ~110ms of the
  main thread on every save, against ~8ms to hand the same payload to the
  purge uncompressed.
  ([upstream #1392](https://github.com/kalkih/mini-graph-card/issues/1392))
- A graph could not shrink into its card and was cut off at the bottom.
- A single-entity card reserved 19.6px on the right for a states container that
  was never filled.
- A card did not fill the cell a Sections view gave it: the host sized to its
  own content, so cards came out the same height whatever `grid_options.rows`
  asked for, and a card taller than its cell overlapped its neighbours.
- The tooltip's time range was sized in `rem` - against the document, not the
  card - so it was the one element which ignored `font_size`.
- The header laid its name and icon out with `justify-content`, which meant an
  unconfigured icon rendered as `loc="undefined"`, matched neither CSS rule and
  sat against the name; a left-aligned header shrank to fit its content, so the
  icon's `margin-left: auto` had no space to push into; and `align_header:
  center` centred the name *and* the icon as a pair rather than the name. The
  header is now a three-column grid and each part is placed explicitly, so an
  icon can no longer end up with no position at all. Taken from
  [upstream #1413](https://github.com/kalkih/mini-graph-card/pull/1413).
- An `icon_image` was never given an alignment at all.
- `npm run build` failed on a clean checkout, because it runs the linter and
  the linter did not pass.

### Faster

`Intl.DateTimeFormat` is built once per locale and options instead of on every
call. A card formats a timestamp per tooltip, axis label and extrema entry, on
every render. The test suite - almost entirely datetime formatting - went from
9.0s to 1.7s.

### Breaking changes

- **`height` is the height of the CARD, not of the graph.** It decides which
  cell the card asks for; a card in a cell of another size follows the cell.
  Use the new `graph_height` to size the graph itself. A `height: 250` which
  used to mean "a 250px graph plus the chrome around it" now means "a 250px
  card". See [Card size](#card-size).
- **Clicking a graph now runs `tap_action`.** It used to do nothing at all - the
  graph swallowed clicks so that clicking a point could not open more-info.
- **On a touch screen a tap reads the card rather than acting on it**, anywhere
  on the card, and `hold_action` is how you act. A touch screen has no hover to
  read a graph with. This includes tapping an individual state, which used to
  open more-info for that entity. See
  [Tapping & holding](#tapping--holding).
- **`line_width`, `bar_spacing` and the point radius are in real pixels.** They
  used to be units of a 500-wide drawing stretched to the card, so they grew on
  a wide card and shrank on a narrow one.
- **`getCardSize()` no longer returns a fixed `3`**, so cards take a different
  amount of space in a Masonry view.
- **Hovering a graph selects the nearest value** rather than only a point
  directly under the cursor, see [Hovering](#hovering). Set
  `hover_mode: point` to get the old behaviour back.
- **`align_header` aligns the NAME, not the name-and-icon pair**, and an unset
  `align_icon` now puts the icon at whichever end the name is not using - so
  `align_header: right` moves the icon to the left instead of leaving both
  right. Set `align_icon` explicitly to pin it. `align_header: default` is no
  longer a value; leave it unset. See
  [Placing the name & icon](#placing-the-name--icon).
- **`show.state: last` now works with `show.points: false`.** It reads the last
  plotted point, and the coordinates only existed when the points were drawn -
  so it used to silently show the current state instead.

### Development

The tests upstream ships are disabled and cannot be run where they are
committed. Here they run with `npm test` (7800+ tests, ~2s) in any timezone,
and CI runs lint, tests and a build on every push.

## Install

> [!IMPORTANT]
> This fork registers the same card name, `custom:mini-graph-card`. **Remove or
> uninstall the official card first** - two copies both define
> `<mini-graph-card>`, and whichever loads second is ignored, so you may be
> testing the one you did not mean to. In the Marketplace (or HACS): uninstall
> *mini-graph-card*, and delete any leftover `www/community/mini-graph-card/` files, including
> `mini-graph-card-bundle.js.gz` (Home Assistant serves the `.gz` in preference
> to the `.js`, so a stale one keeps being used).

### Marketplace (recommended)

Home Assistant 2026.11 and later.

1. Settings → Marketplace → **Add from link**. Adding from a link needs the
   Marketplace connected to GitHub; it asks when you select Add.
2. GitHub link: `https://github.com/Olen/mini-graph-card`, type: **Dashboard**.
3. Install **mini-graph-card**, and reload your browser.

The Marketplace installs the bundle to
`/local/community/mini-graph-card/mini-graph-card-bundle.js` and adds the
resource for you.

### HACS custom repository

Home Assistant before 2026.11.

1. HACS → three-dot menu → **Custom repositories**.
2. Repository: `https://github.com/Olen/mini-graph-card`, type: **Dashboard**
   (called *Lovelace* in older HACS versions).
3. Install **mini-graph-card** from the list, and reload your browser.

HACS installs the bundle to `/hacsfiles/mini-graph-card/mini-graph-card-bundle.js`
and adds the resource for you.

### Manual install

1. Download `mini-graph-card-bundle.js` from the
   [latest release](https://github.com/Olen/mini-graph-card/releases/latest)
   into your `config/www` directory.
2. Add the resource reference as described below.

### CLI install

1. Move into your `config/www` directory.
2. Grab the bundle:

  ```console
  $ wget $(curl -s https://api.github.com/repos/Olen/mini-graph-card/releases/latest \
      | grep browser_download_url | cut -d '"' -f 4)
  ```

3. Add the resource reference as described below.

### Add resource reference

Not needed for a Marketplace or HACS install - they register the resource themselves.

If you configure Lovelace via YAML, add a reference inside your
`configuration.yaml`:

  ```yaml
  resources:
    - url: /local/mini-graph-card-bundle.js?v=2026.8.5
      type: module
  ```

Else, if you prefer the graphical editor, use the menu to add the resource:

1. Make sure advanced mode is enabled in your user profile (click on your user name to get there)
2. Navigate to Settings -> Dashboards -> Resources tab. Hit the orange (+) icon
3. Enter URL `/local/mini-graph-card-bundle.js` and select type "JavaScript Module".
(Use `/hacsfiles/mini-graph-card/mini-graph-card-bundle.js` for a HACS install)
4. Reload your browser.

### Going back to the official card

Uninstall this one in the Marketplace (or HACS), remove it from Custom
repositories, then install *mini-graph-card* from there as usual. The card
config itself needs no changes - unless you used an option this fork added, which the official card does not
know about.

## Updating
**If you have a version older than v0.0.8 installed, please delete the current files and follow the installation instructions again.**

1. Find your `mini-graph-card-bundle.js` file in `config/www` or wherever you ended up storing it.

2. Replace the local file with the latest one attached in the [latest release](https://github.com/kalkih/mini-graph-card/releases/latest).

3. Add the new version number to the end of the cards reference url in your `ui-lovelace.yaml` like below:

  ```yaml
  resources:
    - url: /local/mini-graph-card-bundle.js?v=2026.8.5
      type: module
  ```

*You may need to empty the browsers cache if you have problems loading the updated card.*

## Using the card

We recommend looking at the [Example usage section](#example-usage) to understand the basics to configure this card.
(also) pay attention to the **required** options mentioned below.

### Visual editor

The card can be configured from the dashboard editor: add it from the card
picker, or open an existing card and edit it there. Entities are a list you can
reorder by dragging, and each one opens its own page for a name, a colour, an
axis and its own `show_*` options. Everything else is grouped under
*Appearance*, with bounds, alignment, font sizes and the `show` options folded
into it, and the colour thresholds and the state map below.

**It does not cover every option, and it does not need to.** The card has over
a hundred, and yaml stays the way to reach the rest - which is the same
arrangement Home Assistant's own cards use. Two things make mixing the two
safe:

- **An option the editor does not know is left exactly as it is.** Editing a
  card in the UI never drops the parts of its yaml the form has no field for.
- **`statistics`, `grid_x` and `grid_y` are switches here, objects in yaml.**
  Each is off, on, or a whole block of settings. The switch reads *on* for a
  block, and the block is put back untouched when you change anything else on
  the card, so using the editor cannot flatten a hand-written grid. Switching
  one *off* does remove it - that is what off means.

If you configure your dashboards in yaml, the editor is still the fastest way
to try something: open a card, change it, and read the result off the yaml tab.

### Options

**★** is new in this fork, **◆** exists upstream but behaves differently here — see [What this fork changes](#what-this-fork-changes) for why. Everything unmarked is upstream's and works as it does there.

> [!NOTE]
> Keep the clocks of the Home Assistant server and the device showing the card in sync (NTP). The graph's window ends at the device's own time, so a device that runs behind keeps a fresh change pinned to the right edge until its clock catches up.

An option with a wrong type or value is replaced by its default, with a warning in the browser console (F12 → Console); a broken basic config, such as `entities` that is not a list, shows an error instead of the card. If a card looks wrong, check the console first.

#### Card options
| Name | Type | Default | Since | Description |
|------|:----:|:-------:|:-----:|-------------|
| type ***(required)*** | string |  | v0.0.1 | `custom:mini-graph-card`.
| entities ***(required)*** | list |  | v0.2.0 | One or more sensor entities (along with [static values](#static-lines)) in a list, see [entities object](#entities-object) for additional entity/static value options.
| icon | string |  | v0.0.1 | Set a custom icon from any of the available mdi icons.
| icon_color | string |  | v0.14.0 | Set a custom icon color. Takes precedence over `icon_adaptive_color`. See [Supported color formats](#supported-color-formats).
| icon_image | string |  | v0.12.0 | Override icon with an image url.
| name ◆ | string / list |  | v0.0.1 | Set a custom name which is displayed beside the icon. Can be a [template](#templated-names) or [name items](#names-with-area) (resolved against the first entity).
| unit | string |  | v0.0.1 | Set a custom unit of measurement (`''` value for an empty unit).
| tap_action ◆ | [action object](#action-object-options) |  | v0.7.0 | Action on click/tap, see [Tapping & holding](#tapping--holding).
| hold_action ★ | [action object](#action-object-options) | `more-info` | | Action on a press held for half a second, see [Tapping & holding](#tapping--holding).
| group | boolean | `false` | v0.2.0 | Disable paddings and box-shadow, useful when nesting the card.
| hours_to_show | integer | `24` | v0.0.2 | Specify how many hours of history the graph should present.
| points_per_hour | number | `0.5` | v0.2.0 | Specify amount of data points the graph should display for each hour, *(basically the detail/accuracy/smoothing of the graph)*.
| aggregate_func | string | `avg` | v0.8.0 | Specify [aggregate function](#aggregate-functions) used to calculate point/bar in the graph.
| group_by | string | `interval` | v0.8.0 | Specify type of grouping of data, dynamic `interval`, `week`, `date`, `12h`, `hour`, `30min` or `15min`. A fixed grouping needs `hours_to_show` to be a whole number of its buckets (a multiple of 168 for `week`), and sets `points_per_hour` to one point per bucket.
| update_interval | number |  | v0.4.0 | Specify a custom update interval of the history data (in seconds), instead of on every state change.
| cache ◆ | boolean | `true` | v0.9.0 | Enable/disable local caching of history data, see [Caching](#caching).
| statistics ★ | boolean *or* object |  |  | Read the series from statistics instead of raw history, see [Statistics](#statistics).
| show | list |  | v0.2.0 | List of UI elements to display/hide, for available items see [available show options](#available-show-options).
| animate | boolean | `false` | v0.2.0 | Add a reveal animation to the graph.
| height ◆ | number |  | v0.0.1 | Set a desired height of the **card**, see [Card size](#card-size). Left unset, a card asks for as much as it needs.
| graph_height ★ | number *or* string | `auto` | | How tall the graph is drawn **inside** the card: a number of pixels, a percentage of the card (`60%`), or `auto` to fill what the rest of the card leaves. See [Card size](#card-size).
| bar_spacing | number | `4` | v0.9.0 | Set the spacing between bars in bar graph. Value `-1` is used to place bars on each other. See [examples](#bar-spacing-examples).
| bar_spacing_group | number |   | 0.14.0 | Set an additional spacing between bar groups (multiple entities) in bar graph. Fallback to `bar_spacing` if undefined; if `bar_spacing: -1` - then a default `4` value is used. See [examples](#bar-spacing-examples).
| line_width | number | `5` | v0.0.1 | Set the thickness of the line.
| line_style | string |  | v0.14.0 | Set the style of the line (see [Line styles](#line-styles)).
| line_color | string/list | `var(--accent-color)` | v0.0.1 | Set a custom color for the graph line, provide a list of colors for multiple graph entries. See [Supported color formats](#supported-color-formats).
| color_thresholds | list |  | v0.2.3 | Set thresholds for dynamic graph colors, see [Line color object](#line-color-object).
| color_thresholds_transition | string | `smooth` | v0.4.3 | Color threshold transition, `smooth` or `hard`.
| decimals | integer |  | v0.0.9 | Specify the exact number of decimals to show for number values, see [Number format](#number-format).
| format ★ | string | `number` | v2026.8.16 | Set to `duration` to write values as `[h:]mm:ss`, see [Duration format](#duration-format).
| hour24 | boolean |  | v0.2.1 | Set to `true` to display times in 24-hour format. See more details [here](#custom-format-for-datetime-values).
| datetime_format | string | | v.0.14.0 | Set a custom [format](#custom-format-for-datetime-values) for datetime values.
| font_size | number | `100` | v0.0.3 | Adjust the font size of the state, as percentage of the original size.
| font_size_header | number | `14` | v0.3.1 | Adjust the font size of the header, size in pixels.
| font_size_state ★ | number |  |  | Adjust the font size of the current state, size in pixels. The unit follows at the same proportion as by default.
| font_size_secondary ★ | number |  |  | Size of the states shown beside the primary one, in pixels. Its unit follows in proportion, as the primary state's does.
| font_size_legend ★ | number |  |  | Size of the legend, in pixels.
| font_size_extrema ★ | number |  |  | Size of the extrema row, in pixels.
| font_size_labels ★ | number |  |  | Size of the axis, [grid](#grid-lines) and static-value labels, in pixels.
| density ★ | string | `auto` | | How much padding a card spends between its rows: `comfortable` (16px), `compact` (8px), or `auto` to compact a card too short to afford it. See [Density](#density).
| align_header ◆ | string |  | v0.2.0 | Set the alignment of the **name** in the header: `left`, `right` or `center`. See [Placing the name & icon](#placing-the-name--icon).
| align_icon ◆ | string |  | v0.2.0 | Set the alignment of the icon: `left`, `right` or `state`. Left unset the icon takes the end opposite the name. A `right` icon shares its corner with a `top-right` state, see [Card size](#card-size). See [Placing the name & icon](#placing-the-name--icon).
| grid_x ★ | boolean *or* [grid object](#grid-lines) | `false` | | Draw vertical grid lines at real clock boundaries, see [Grid lines](#grid-lines). `true` uses the defaults.
| grid_y ★ | boolean *or* [grid object](#grid-lines) | `false` | | Draw horizontal grid lines at round values, see [Grid lines](#grid-lines). `true` uses the defaults.
| hover_mode ★ | string | `nearest` | | How a value is picked when hovering the graph: `nearest` selects the point closest to the cursor from anywhere in the graph, `point` only when the cursor is over the point itself. See [Hovering](#hovering).
| align_state ◆ | string | `left` | v0.2.0 | Set the alignment of the current state: `left`, `right`, `center`, or `top-left`, `top-right`, `bottom-left`, `bottom-right` to pin it to a corner of the card, see [Card size](#card-size) - a `top-*` state wants `align_icon: state` or `left` to stay clear of the icon.
| y_axis | [Y-axis object](#y-axis-object) |  | v0.14.0 | Per-axis bounds, decimals and value factor, see [Y-axis object](#y-axis-object).
| smoothing ◆ | boolean | `true`, `false` for binary sensors | v0.8.0 | Whether to make graph line smooth. The line is curved through the measured values, never past them - points, hover labels and `state: last` always read real data.
| state_map | [state map object](#state-map-object) |  | v0.8.0 | Labels for states, for all entities: text states drawn as numbers, or words for numeric ranges. An entity's own `state_map` replaces it.
| logarithmic | boolean | `false` | v0.10.0 | Use a logarithmic scale for the graph (see [Logarithmic options](#logarithmic-options)).
| baseline | number |  | v0.14.0 | Where a fill ends and bars grow from (see [Baseline](#baseline)). Formerly `fill_baseline`.



#### Entities object
Entities may be listed directly (as per `sensor.temperature` in the example below), or defined using
properties of the Entity object detailed in the following table (as per `sensor.pressure` in the example below).

| Name | Type | Default | Description |
|------|:----:|:-------:|-------------|
| entity ***(required)*** | string |         | Entity id of the sensor. Either `entity` or `static_value` must be defined.
| attribute | string |         | Retrieves an attribute or [sub-attribute (attr1.attr2...)](#accessing-attributes-in-complex-structures) instead of the state
| static_value | number |         | Set a value for a [static line](#static-lines). Either `entity` or `static_value` must be defined.
| name ◆ | string / list |         | Set a custom display name, defaults to the name Home Assistant's own cards show for the entity (its friendly_name before HA 2025.10) or a `Static` label for a [static value](#static-lines). Can be a [template](#templated-names) or [name items](#names-with-area).
| animate | boolean |         | Override for a reveal animation to the graph.
| line_width | number |         | Override for a thickness of the line.
| line_style | string |   | Override the style of the line (see [Line styles](#line-styles)).
| color | string |         | Set a custom color, overrides all other color options including thresholds. See [Supported color formats](#supported-color-formats).
| color_thresholds | list |  | v0.14.0 | Override the thresholds for dynamic graph colors.
| color_thresholds_transition | string |  | v0.14.0 | Override the color threshold transition.
| unit | string |         | Set a custom unit of measurement, overrides `unit` set in base config (`''` value for an empty unit).
| aggregate_func | string |         | Override for aggregate function used to calculate point on the graph, `avg`, `median`, `min`, `max`, `first`, `last`, `sum`.
| decimals | integer |    | Override the exact number of decimals to show for number values, see [Number format](#number-format).
| format ★ | string |    | Override the value format, `number` or `duration`, see [Duration format](#duration-format).
| show_state | boolean |         | Display the current state.
| show_legend_state | boolean |  false  | Display the current state as part of the legend.
| show_indicator | boolean |         | Display a color indicator next to the state.
| show_graph | boolean |         | Set to false to completely hide the graph.
| graph | string |         | `line`, `bar` or `range`: draw this entity differently from the card's `show.graph`, see [Lines and bars together](#lines-and-bars-together) and [Range bars](#range-bars).
| range | object |         | Where a range bar's low, high & marker come from, see [Range bars](#range-bars).
| trend | boolean / object |         | Draw a moving-average trend line behind the entity's line and show its slope under the state, see [Trend](#trend).
| ignore_values | number / list |         | Values the entity reports instead of no value - say `-1` for "nothing measured yet" - left out of the graph, and shown as unknown when it is the current state. A statistics row partly made of one (its min or max) is left out too.
| state_map | [state map object](#state-map-object) |         | This entity's own state map, instead of the card's.
| show_line | boolean |         | Set to false to hide the line.
| show_fill | boolean |         | Set to false to hide the fill.
| show_points | boolean |         | Set to false to hide the points (see a note below).
| show_legend | boolean |         | Set to `false` to leave the entity out of the legend - say, a [static value](#static-lines) drawn as a limit.
| show_static_inactive | boolean |         | Set to true to disable hiding the line when a point of a line of another entity selected; meaningful for a [static line](#static-lines) only.
| state_adaptive_color | boolean |         | Make the color of the state adapt to the entity/static value color.
| y_axis | string |         | If 'secondary', displays using the secondary Y-axis on the right.
| statistics ★ | boolean *or* object |         | Override statistics for this entity only, see [Statistics](#statistics).
| fixed_value | boolean |         | Set to true to graph the entity's current state as a fixed value instead of graphing its state history.
| smoothing | boolean |         | Override for a flag indicating whether to make graph line smooth.
| logarithmic | boolean |         | Override logarithmic scaling for this entity only (see [Logarithmic options](#logarithmic-options)).
| baseline | number |   | This entity's own `baseline`, see [Baseline](#baseline).

Note: the "points" term is only applicable to a "line" graph, not to a "bar" graph.

```yaml
entities:
  - sensor.temperature
  - entity: sensor.pressure
    name: Pressure
    show_state: true
  - sensor.humidity
```

#### Available show options
All properties are optional.

| Name | Default | Options | Description |
|------|:-------:|:-------:|-------------|
| name | `true` | `true` / `false` | Display name.
| icon | `true` | `true` / `false` | Display icon.
| state | `true` | `true` / `false` / `last` / `overall` / `overall_<func>` | Display current state. `last` will show the last graph point's or bar's value (fallback to `true` if points are not shown for a line graph). `overall` shows one value for the whole period, see [Overall value](#overall-value).
| graph | `line` | `line` / `bar` / `range` / `false` | Display option for the graph. If set to `bar` or `range` a maximum of `96` bars will be displayed. An entity can override it with its own `graph`. See [Range bars](#range-bars).
| fill | `true` | `true` / `false` / `fade` | Display the line graph fill.
| points | `hover` | `true` / `false` / `hover` | Display graph data points (for a line graph only).
| legend | `true` | `true` / `false` / `below` | Display the graph legend (only shown when graph contains multiple entities); `below` - place below a graph.
| average | `false` | `true` / `false` / `below` | Display average information; `below` - place below a graph.
| extrema | `false` | `true` / `false` / `below` | Display max/min information; `below` - place below a graph.
| info_hide_unit | `false` | `true` / `false` | Do not show a unit for the average & max/min information.
| labels ◆ | `hover` | `true` / `false` / `hover` | Display axis labels: the Y-axis bounds, and the labels of a [grid](#grid-lines) on either axis. `false` removes all axis text from the card.
| labels_secondary | `hover` | `true` / `false` / `hover` | Display secondary Y-axis labels.
| name_adaptive_color | `false` | `true` / `false` | Make the name color adapt with the primary entity/static value color.
| icon_adaptive_color | `false` | `true` / `false` | Make the icon color adapt with the primary entity/static value color.
| loading_indicator | `true` | `true` / `false` | Show loading indicator while attempting to retrieve a history.
| graph_order | `direct` | `direct` / `reversed` | Define an order of displaying graphs (see [Graphs order](#graphs-order)).


#### Line color object
See [dynamic line color](#dynamic-line-color) for example usage.

| Name | Type | Default | Description |
|------|:----:|:-------:|-------------|
| value ***(required [except in interpolation (see below)](#line-color-interpolation-of-stop-values))*** | number |  | The threshold for the color stop.
| color ***(required)*** | string |  | Color, e.g. `'#008080'`. See [Supported color formats](#supported-color-formats).

##### Line color interpolation of stop values
As long as the first and last threshold stops have `value` properties, intermediate stops can exclude `value`; they will be interpolated linearly. For example, given stops like:

```yaml
color_thresholds:
  - value: 0
    color: "#ff0000"
  - color: "#ffff00"
  - color: "#00ff00"
  - value: 4
    color: "#0000ff"
```

The values will be interpolated as:

```yaml
color_thresholds:
  - value: 0
    color: "#ff0000"
  - value: 1.333333
    color: "#ffff00"
  - value: 2.666667
    color: "#00ff00"
  - value: 4
    color: "#0000ff"
```
The example above will result in the following colors of the graph: if value is
* between `0` (including this value) and  `1.33333`, the color is `#ff0000`,
* between `1.33333` (including this value) and `2.666667`, the color is `#ffff00`,
* between `2.666667` (including this value) and `4`, the color is `#00ff00`,
* equal to or more than `4`, the color is `#0000ff`.

As a shorthand, you can just use a color string for the stops that you want interpolated:

```yaml
  - value: 0
    color: "#ff0000"
  - "#ffff00"
  - "#00ff00"
  - value: 4
    color: "#0000ff"
```

#### Action object options

All card's area - except a graph part - supports processing of actions.
By default, tapping on an element opens a `more-info` dialog:
1. For "state" elements - the dialog is opened for a corresponding graph entity (not processed for a [static value](#static-lines)).
2. For "legend" elements - same as above.
3. For other card's areas (except a graph part) - the dialog is opened for the 1st graph entity (not processed for a [static value](#static-lines)).

| Name | Type | Default | Options | Description |
|------|:----:|:-------:|:-----------:|-------------|
| action | string | `more-info` | `more-info` / `navigate` / `call-service`  / `url` / `none` | Action to perform.
| entity | string |  | Any entity id | Override default entity of `more-info`, when  `action` is defined as `more-info`.<br>Note that this override is not applied when a "state" or a "legend" elements are tapped - in these cases always a corresponding graph entity is processed.
| service | string |  | Any service | Service to call (e.g. `media_player.toggle`) when `action` is defined as `call-service`.
| service_data | object |  | Any service data | Service data to include with the service call (e.g. `entity_id: media_player.office`).
| navigation_path | string |  | Any path | Path to navigate to (e.g. `/lovelace/0/`) when `action` is defined as `navigate`.
| url | string |  | Any URL | URL to open when `action` is defined as `url`.

#### State map object
A `state_map` puts labels on states, in one of two modes:

- **strict** (the default): for text states, like `on`/`off`. Each state is
  drawn at its position in the map (0, 1, ...), so the **order matters**, and
  shown as its label. A state the map does not list is drawn as it is.
- **relaxed** (`keep_values: true`): for numbers. The graph keeps the real
  values; a value an entry matches is shown as that entry's label, like
  `Danger` for anything from 750 up.

A label is shown for the current state, the hovered value, the legend and the
extrema. The min/max labels of an axis show the labels of a strict map: the
only entity's own map, or the card's when no entity on the axis has its own.
Otherwise, and for a relaxed map, they stay numbers.

Set `state_map` on the card for all entities, or on an entity for that one.
An entity's own map replaces the card's, so a binary sensor can carry its own
next to numeric sensors. A `state_map` under `y_axis.primary`/`secondary`
(upstream's per-axis map) is not supported: it logs a warning and is ignored.

It is a list of entries (strict), or an object with these options:

| Name | Type | Default | Description |
|------|:----:|:-------:|-------------|
| map ***(required)*** | list |  | The entries.
| keep_values | boolean | `false` | `true` for a relaxed map.
| label | string |  | Label for every entry that sets none of its own.
| hide_unit | boolean | `false` | Show a label without the unit, for every entry that does not say otherwise.

An entry is a value, or an object:

| Name | Type | Default | Description |
|------|:----:|:-------:|-------------|
| value | string |  | The state to match. Required in a strict map; in a relaxed one, a number, or use `min`/`max` instead.
| label | string | the value | What to show instead. In a relaxed map an entry with only `min`/`max` defaults to `${min} .. ${max}`.
| tolerance | number | `0` | Relaxed only: match values within `value ± tolerance`, both ends included.
| min / max | number |  | Relaxed only: match values from `min` up to, but not including, `max`.
| hide_unit | boolean |  | Show this entry's label without the unit.

A label can include `${raw}` (the value as it would have been shown),
`${value}`, `${tolerance}`, `${min}` and `${max}`; one the entry does not set
is left empty. In a strict map only `${value}` has a value.

```yaml
state_map:
  keep_values: true
  hide_unit: true
  map:
    - min: 650
      max: 750
      label: Warning - ${raw}
    - min: 750
      max: 5000
      label: Danger
```

A strict map is matched by the state's text, so a sensor whose states are `"1"`
and `"0"` is labelled by what it reads, whatever order the map lists them in.

Reordering a strict map changes where states are drawn; with `cache` on, clear
the browser's cache afterwards, or cached history is drawn in the old order.

#### Y-axis object
Options that belong to one Y-axis live under `y_axis.primary` or
`y_axis.secondary`:

```yaml
type: custom:mini-graph-card
entities:
  - sensor.temperature
  - entity: sensor.humidity
    y_axis: secondary
y_axis:
  primary:
    lower_bound: ~0
    upper_bound: ~30
    min_bound_range: 5
    decimals: 1
  secondary:
    lower_bound: 0
    upper_bound: 100
    decimals: 0
```

| Name | Type | Default | Description |
|------|------|---------|-------------|
| lower_bound | number *or* string |  | Fixed lower bound for the axis. A string starting with `~` (e.g. `~50`) is a soft bound.
| upper_bound | number *or* string |  | Fixed upper bound for the axis. A string starting with `~` (e.g. `~50`) is a soft bound.
| min_bound_range | number |  | Applied last: the smallest range the axis will span, so small changes do not look large. A bound you set stays where it is and the range grows on the other side, so `lower_bound: ~0` with no upper bound keeps 0 at the bottom; with no bounds, or both set the same way, it grows equally up and down; with one fixed and one soft (`~`), on the soft side.
| decimals | integer |  | Exact number of decimals for this axis's labels, see [Number format](#number-format).
| value_factor | number *or* object |  | Scale the values on this axis, see [Value factor](#value-factor).
| labels | list | `[max, min]` | Which bound labels the axis shows: `max`, `min`, `zero` or `all`. A bound left out is hidden but keeps its place; `zero` adds a `0` at the zero line when the axis crosses it, unless a shown bound label is already there. A [`grid_y`](#grid-lines) with labels replaces these labels, and its lines include 0.
| invert | boolean | `false` | Draw low values at the top, for a value where less is better (a ping) or one counted downwards (the depth to water in a well). Bars and fill start from the top edge unless a `baseline` is set. See [Opposing graphs](#opposing-graphs).

`y_axis` itself also takes `zero_position`: where the zero line sits, from `0`
(top) to `1` (bottom), on both axes. Each axis's range is widened - never
narrowed - until 0 lands there, and bars and fill start from it unless a
`baseline` says otherwise. See [Opposing graphs](#opposing-graphs).

`y_axis.same_scale` gives both axes one range, wide enough for both, so two
series of the same kind compare truthfully. Unset, opposing graphs (a fixed
zero line, one axis inverted) share it when all their entities have the same
unit; `true` or `false` decides for any card.

##### Deprecated flat options
The older flat spellings still work and are migrated automatically, with a
warning in the browser console. Setting both wins for the `y_axis` one.

| Deprecated | Use instead |
|------------|-------------|
| `lower_bound` | `y_axis.primary.lower_bound` |
| `upper_bound` | `y_axis.primary.upper_bound` |
| `min_bound_range` | `y_axis.primary.min_bound_range` |
| `decimals_primary_labels` | `y_axis.primary.decimals` |
| `value_factor` | `y_axis.primary.value_factor` |
| `lower_bound_secondary` | `y_axis.secondary.lower_bound` |
| `upper_bound_secondary` | `y_axis.secondary.upper_bound` |
| `min_bound_range_secondary` | `y_axis.secondary.min_bound_range` |
| `decimals_secondary_labels` | `y_axis.secondary.decimals` |
| `value_factor_secondary` | `y_axis.secondary.value_factor` |

#### Value factor

Defines a coefficent (factor) applied to displayed values (including Y-axis labels).
There is one option per axis - `y_axis.primary.value_factor` & `y_axis.secondary.value_factor`:
1. If neither is defined, a default "1" factor is used (values are shown w/o any conversion).
2. If only `y_axis.primary.value_factor` is defined - it is applied to all entities except those with `y_axis: secondary`.
3. If only `y_axis.secondary.value_factor` is defined - it is applied to all entities with `y_axis: secondary`.
4. If both are defined - they are applied to entities without and with `y_axis: secondary` correspondingly.

A per-entity `value_factor` overrides both.

Each option can be defined either as a `number` or an `object` (see below).

A `number` value is a legacy format and defines an "exponent". Can be used for a unit conversion (e.g. convert Watts to kilo Watts); a negative value can be used to scale down (e.g. convert kilo Watts to Watts).
Any non-numerical value leads to a fallback to a default "1" factor.

An `object` value can be used to define either an "exponent" factor or a "scale" factor, see below:

| Name | Type | Default | Description |
|------|:----:|:-------:|-------------|
| type ***(required)*** | string |  | `exponent` or `scale`.<br>`exponent` - factor is an exponent (can be negative to scale down).<br>`scale` - factor is a multiplier (can be negative to get a negative value).
| factor ***(required)*** | number |  | A value of an exponent or a scale.

Invalid values (absent/undefined/invalid `type` or `factor`) passed in the object lead to a fallback to a default "1" factor.


### Aggregate functions
Recorded values are grouped in time buckets which are determined by `group_by`, `points_per_hour` configuration.
These buckets are converted later to single point/bar on the graph. Aggregate function defines the methods of that conversion.

| Name | Since | Description |
|------|:-------:|-------------|
| `avg` | v0.8.0 | Average
| `median` | v0.11.0 | Median
| `min` | v0.8.0 | Minimum - lowest value
| `max` | v0.8.0 | Maximum - largest value
| `first` | v0.9.0 |
| `last` | v0.9.0 |
| `sum` | v0.9.2 |
| `delta` | v0.9.4 | Calculates difference between max and min value
| `diff` | v0.11.0 | Calculates difference between first and last value

### Overall value
`show: {state: overall}` shows one value for the whole period instead of the
current state: the card's (or the entity's) `aggregate_func` over everything in
the graph. `overall_<func>` picks another function, so a line of hourly
averages can show `overall_max`, the highest reading of the day, and an energy
meter can show `overall_diff`, what was used over the period.

It applies to the main state and to entities with `show_state: true`, and works
for an entity with `show_graph: false` too. Hovering the graph still shows the
hovered value.

- The reading that was current when the period started counts as its first, so
  `diff` and `delta` cover the whole period.
- `avg` weighs each reading by how long it held, from the start of the period
  until now: a sensor that sat at 20 °C for 23 hours and then reported 25 °C five
  times in the last hour averages about 20.2, not 24. Time spent unavailable is
  left out. The other functions use the readings as they are.
- A static value is shown as it is.

### Caching

A card keeps the rows the recorder returned, so the next load asks only for
what has happened since. What that saves depends entirely on the entity: a
sensor that reports every half hour costs about 6ms to fetch a whole day of,
and caching it saves nothing worth measuring, while a power meter that changes
every few seconds costs 384ms for the same day - and 9.6 seconds for a
fortnight. Long windows are better served by [statistics](#statistics), which
are aggregated by the server and are not cached at all.

**A cached window is fetched again from scratch once it is old enough** - after
`hours_to_show`, or a day, whichever is shorter. Nothing re-reads a cached row
otherwise: the card appends to it and trusts it, so a recorder that was purged,
restored or corrected would otherwise show through for as long as the card was
open. Two impossible states are rejected as well: a record written by a clock
ahead of this one, and one holding a row newer than the entity's own last
update.

If a graph is showing something the recorder disagrees with, `cache: false` is
the way to rule the cache out.

### Placing the name & icon

The header holds two things, and they are placed relative to each other rather
than each being positioned on its own. `align_header` sets where the **name**
goes; `align_icon` sets where the icon goes, and left unset the icon simply
takes the end the name is not using.

| `align_header` | `align_icon` | Name | Icon |
|---|---|---|---|
| unset | unset | left | right |
| `left` | unset | left | right |
| `center` | unset | centre | right |
| `right` | unset | right | **left** |
| unset | `left` | right | left |
| unset | `right` | left | right |
| `center` | `left` \| `right` | centre | as set |
| any | `state` | as set | out of the header, beside the current state |

`align_icon` wins where they disagree: setting it pins the icon and the name
takes the other end. With `show.icon: false` the name follows `align_header`
alone, and with `show.name: false` an unset `align_icon` leaves the icon on the
right.

The header is a three-column grid - icon, name, icon - so a long name is
truncated rather than pushing the icon off the card, and nothing shrink-wraps.

### Card size

The card reports its size to Home Assistant, so it is laid out correctly
without a manual `grid_options` in a Sections view or a `card_mod` height.

- In a **Sections view** `getGridOptions()` reports a desired number of rows,
  counted from `height` plus whatever the card shows - a header, a state, a
  legend, extrema. `min_rows` allows the card to be resized smaller. A
  `grid_options` in a config still wins over both.
- In a **Masonry view** `getCardSize()` reports the same height in 50px units,
  instead of a fixed `3` as before.

A state pinned to a corner with `align_state` is taken out of the flow, so it
takes no row of its own and the graph gets that space. It overlays the card, so
`top-right` is the one that fits alongside a header; `top-left` shares its row
with the name and icon, and a `bottom-*` state sits over the graph. Combine
those with `show.name: false` or a series that stays clear of that corner.

**A `top-*` state shares its corner with the icon**, which `align_icon` puts at
the `right` of the header by default. Pair them:

- `align_icon: state` moves the icon out of the header to sit beside the state
  itself, wherever that is pinned. This is usually what you want.
- `align_icon: left` leaves the icon in the header, at the opposite end from a
  `top-right` state.

```yaml
type: custom:mini-graph-card
align_state: top-right
align_icon: state
font_size_state: 21
entities:
  - sensor.outside_temperature
```

#### Two heights

`height` and `graph_height` answer different questions, and neither is expressed
in the other's terms:

| | Question | Effect |
|---|---|---|
| `height` | how big is the **card**? | what cell the card asks Home Assistant for |
| `graph_height` | how tall is the **graph** inside it? | only what is drawn |

`height` is a *desired* height, not a fixed one: a card placed in a cell of a
different size follows the cell. Left unset, the card asks for as much as its
own chrome needs plus a normal graph - which is what it always took.

`graph_height` defaults to `auto`: the graph is a row like any other and takes
whatever the header, state and legend leave. Give it a number of pixels or a
percentage of the card instead, and it comes out of the flow and is **anchored
to the bottom of the card** - so the taller it is, the more of the card's own
chrome it sits behind:

```yaml
type: custom:mini-graph-card
height: 250            # a 250px card...
graph_height: 100%     # ...with the graph behind everything in it
align_state: top-right
align_icon: state
entities:
  - sensor.outside_temperature
```

At `100%` the graph is a backdrop with the name, state and extrema floating over
it. Smaller values are useful in their own right: `60%` is a sparkline across
the bottom of a card, with the chrome in the clear above it.

A graph is redrawn for the size it really got, so nothing is scaled: a `viewBox`
matches its element 1:1. `line_width`, `bar_spacing` and a point radius are
therefore in real pixels; previously they were in units of a 500-wide drawing
stretched to a card, so they grew on a wide card and shrank on a narrow one.

### Density

A card spends 16px between each of its rows - the header, the state, the graph,
the extrema. On a card with a header and a state that is 48px before the graph
is drawn at all, which is fine on a tall card and most of the card on a short
one.

`density: compact` spends 8px instead. Nothing else changes: every part of the
card has a font size of its own (`font_size_header`, `font_size_state`,
`font_size_secondary`, `font_size_legend`, `font_size_extrema`,
`font_size_labels`), so padding and type are separate decisions.

`density: auto`, the default, uses the compact padding when a card is too short
to give the graph room after its chrome, and the comfortable padding otherwise.
It reacts to the height the card is **given**, so it only ever triggers where
something outside sets that: a cell in a Sections view. A Masonry card grows to
fit its own content, so there is nothing there to adapt to and `auto` leaves it
comfortable.

```yaml
type: custom:mini-graph-card
entities:
  - sensor.outside_temperature
density: compact
font_size_state: 18
```

### Grid lines

> [!NOTE]
> `grid_x`/`grid_y` draw lines **inside the graph**. They are unrelated to Home
> Assistant's own `grid_options`, which says how many columns and rows a card
> takes up in a Sections view.

Both take `true` for the defaults, or an object:

```yaml
type: custom:mini-graph-card
entities:
  - sensor.outside_temperature
hours_to_show: 336
grid_x: true
grid_y:
  step: 5
  labels: always
```

#### Grid object

| Name | Default | Options | Description |
|------|:-------:|---------|-------------|
| interval | `auto` | `5minute` / `15minute` / `hour` / `6hour` / `day` / `week` / `month` | **`grid_x` only.** How often a line is drawn. `auto` picks from `hours_to_show`, then coarsens further on a narrow card.
| step | `auto` | number | **`grid_y` only.** Distance between lines, in the entity's units. `auto` picks a round step - 1, 2 or 5 times a power of ten - aiming for a handful of lines, fewer on a short card.
| axis | `primary` | `primary` / `secondary` | **`grid_y` only.** Which Y axis the lines follow. Only one can be gridded; two sets of horizontal lines on different scales would be unreadable.
| labels | `hover` | `hover` / `always` / `true` / `false` | Whether the lines are named, and when. `hover` reveals them with the card, as `show.labels` does. `true` means `always`.
| minor | `0` | number | Lighter lines to draw between each pair of full ones. `2` gives thirds. The full lines then take more colour of their own, so the grid still reads as a hierarchy.
| color | | any CSS colour | Overrides the theme's colour for this card.
| width | `1` | number | Line width in pixels.

**Lines land on something real.** A `day` line sits on *local midnight*, a `6hour`
line on 00:00/06:00/12:00/18:00, a `month` line on the 1st - not at a fixed
distance back from the right-hand edge. That is the point of the feature: it
answers "when did a new day start", not "how long ago was that". Value lines
are the same idea: they land on 20/25/30 rather than dividing the bounds into
17.3/21.6/25.9.

**A small card gets fewer lines.** An automatic `interval` or `step` coarsens
until the lines are at least 32px apart, so a 100px-wide card does not receive
the thirteen lines a 600px one would. An `interval` or `step` you write yourself
is always obeyed - if you ask for it, you get it.

#### Which labels appear, and when

`grid_x` labels only name intervals which carry a date - `day`, `week` and
`month`. An hourly grid draws no labels: a dozen of them reading "13:00" costs
more than it says. Labels also thin out to every 2nd, 3rd... when the card is
too narrow to fit them all.

The switches interact like this:

| Option | Effect on lines | Effect on labels |
|---|---|---|
| `grid_x: false` (default) | no vertical lines | none |
| `grid_x: {labels: false}` | lines drawn | that grid is never named |
| `show.labels: false` | **lines still drawn** | no labels at all - neither axis, whatever `labels: always` says |
| `show.labels_secondary: false` | lines still drawn | no labels for a `grid_y` on the secondary axis |

Two rules worth stating plainly:

- **`show.labels` never turns the grid off.** It is about text, not lines. To
  remove the lines, set `grid_x`/`grid_y` to `false`.
- **`show.labels: false` beats `labels: always`.** It is the card's switch for
  axis text of any kind, so an explicit "no labels" wins over a per-grid
  preference. Use `grid_x: {labels: false}` to silence one grid & leave the
  other alone.

Colours come from `mcg-grid-color` and `mcg-grid-major-color`, see
[Theme variables](#theme-variables).

### Hovering

Hovering a graph shows the value at the point under the cursor. A point is as
wide as the line, so hitting one means chasing a circle a few pixels across, and
every miss drops the reading back to the current state - which is the flicker
in [upstream #1357](https://github.com/kalkih/mini-graph-card/issues/1357).

With the default `hover_mode: nearest` the cursor no longer has to be on a
point at all:

- **X picks the moment.** Anywhere in the graph, the point nearest the cursor
  horizontally is selected, so moving straight up or down never changes the
  time being read.
- **Y picks the entity.** With several entities, the curve the cursor is
  closest to wins. An entity whose data does not reach that part of the graph
  is never selected, however close its curve happens to be.
- A reading only clears when the cursor leaves the graph, so there is nothing
  to flicker.
- Dragging a finger across a graph works the same way, which makes a value
  readable on a phone.

Bars behave the same: a bar is selected from anywhere above it, not only from
the part that is painted.

While one entity is being read the others fade back, but stay faintly visible -
the selection changes wherever two curves cross, and blanking the others would
make the graph jump about. `--mcg-inactive-opacity` sets how faint, `0` hides
them as before. Reading a single bar fades nothing: the bars of all entities
stand side by side, and fading them would flicker as the cursor moves along.
The labels of the other Y-axis are hidden while an entity is being read.

The selected point is marked, whether or not `show.points` draws the points.
Set `hover_mode: point` for the old behaviour, where only the point itself
responds.

```yaml
type: custom:mini-graph-card
entities:
  - sensor.bedroom_temp
  - sensor.living_room_temp
hover_mode: nearest
```

### Tapping & holding

A click anywhere on the card runs `tap_action`, and a press held for half a
second runs `hold_action` - which defaults to `more-info`, as stock Home
Assistant cards do. A pointer that moves more than a few pixels is a scroll or a
drag, not a hold.

**On a touch screen a tap reads the card and a hold acts on it.** There is no
hover to read a graph with, so the tap has to do it - and it does so anywhere on
the card, with no boundary to find:

| | Tap / click | Hold |
|---|---|---|
| Mouse, pen | `tap_action` anywhere, graph included | `hold_action` |
| Touch | reads the value nearest the tap | `hold_action` |

A tap reads wherever it lands, including over the header and the state, because
a graph can be drawn behind either (see [Card size](#card-size)) and hunting for
the edge of it is not something a card should ask of anyone. A card with no
graph to read has nothing to show, so a tap there acts as a click does.

This keys off the input device that produced the gesture, not off the browser or
the screen, so a laptop with a touchscreen behaves correctly for each gesture in
turn. Set `hold_action: {action: none}` to switch holding off.

On a card showing several entities, an action applies to **the entity being
read** - the line the cursor is nearest, or the legend entry under it - rather
than always the first one. Naming an entity in the action itself still wins.

An action may be written either way - `hold_action: more-info` and
`hold_action: {action: more-info}` mean the same thing.

### Statistics

By default a series is read from the recorder's raw history. That history is
bounded by the recorder's `purge_keep_days`, and it gets expensive over long
spans - every state row in the window is fetched and then bucketed client side.

Setting `statistics` reads the series from Home Assistant's statistics
instead. Those are pre-aggregated server side and kept far longer than raw
history, so a wide graph costs a fraction of the rows.

The difference grows with the window. A two-week graph on a frequently updated
sensor fetches every recorded state - tens of thousands of rows per entity,
which the card then buckets in the browser. The same graph from hourly
statistics is a few hundred points, already aggregated. On a dashboard with
many graphs, or a card with several tabs at different time ranges, that is the
difference between a page that takes a long time to become usable and one that
loads promptly, and between switching a tab being a noticeable wait and being
immediate.

It is worth it for long windows only. Short ones are cheap from raw history
anyway, and statistics would cost accuracy and freshness for nothing - see the
notes below.

```yaml
type: custom:mini-graph-card
hours_to_show: 336
points_per_hour: 1
entities:
  - entity: sensor.outside_temperature
    statistics: true
```

| Option | Type | Default | Description
|--------|------|---------|------------
| period | string | derived from `hours_to_show` | `5minute`, `hour`, `day`, `week`, `month` or `year`.
| type | string | see below | Which statistic to plot: `mean`, `min`, `max`, `sum`, `state` or `change`.

```yaml
entities:
  - entity: sensor.outside_temperature
    statistics:
      period: hour
      type: max
```

`statistics` may be set per entity or card-wide, in which case it applies to
every entity that does not override it. `statistics: true` is shorthand for
the defaults, and `statistics: false` on an entity opts it back out.

Notes:

- Only entities with a `state_class` have statistics; the card logs a warning
  if there are none for an entity.
- Which types exist depends on the `state_class`: `measurement` has `mean`,
  `min` and `max`, `measurement_angle` has `mean` only (a circular mean),
  `total` and `total_increasing` have `sum`, `state` and `change`. The card
  reads the available types from a response, so a type which is not there is
  replaced by a default one, with a warning in a console.
- When `type` is not set, `mean` is used if it is available, otherwise `state`
  - the reading a raw history would show. Use `change` to plot a consumption
  per period instead, which is usually what is wanted for an energy, water or
  gas sensor.
- Home Assistant retains `5minute` statistics for a limited window (10 days by
  default) and hourly statistics indefinitely. When `period` is not set it is
  derived from `hours_to_show` so a long graph does not ask for data that has
  already been purged.
- Statistics are aggregated into fixed periods, so `points_per_hour` beyond one
  point per period only produces empty buckets.
- The whole window is refetched on update rather than appended to the cached
  tail, because a period's bucket is revised until that period completes.
- `statistics` cannot be combined with `attribute` or a strict `state_map`.
  Statistics hold numeric aggregates of the state, so there is no attribute to
  read and no non-numeric state to map. Either combination logs a warning and
  the entity falls back to raw history, which honours both options. A relaxed
  `state_map` (`keep_values: true`) only relabels numbers, so it works with
  statistics.
- Values arrive in the entity's own unit. Home Assistant converts a statistic
  from the unit it was recorded in to the entity's current
  `unit_of_measurement` before returning it, which is the unit the card labels
  the axis with.

### Static lines

A static horizontal line is drawn for a user-defined static value.
Can be used in various applications like drawing a threshold line or a zeroth X-axis.

Notes:
1. Like a dynamic graph for an entity (defined by an `entity` option), a static line (defined by a `static_value` option) can use other applicable options: `name`, `line_width`, `line_style`, `color`, `unit`, `decimals`, `show_...`, `state_adaptive_color`, `y_axis`.
2. When `graph: bar`, a `static_value` entry is rendered as a set of constant bars.
3. Displaying extrema/average values is not supported for `static_value` entries.

See examples [below](#displaying-static-lines).

### Number format

Options `decimals` defined "card-wide" and/or for some entity/[static value](#static-lines) are used to set an exact number of decimals according to the following rules:
1. For state & attribute values, static values:
- if none `decimals` option is defined - a default presentation (see a note below) is used;
- if "card-wide" `decimals` is defined - this value is used;
- if `decimals` for some entity is defined - this value is used for this entity.
2. For extrema & average values (supported for the 1st entity only):
- if none `decimals` option is defined - a default presentation is used;
- if "card-wide" `decimals` is defined - this value is used;
- if `decimals` is defined for the 1st entity - this value is used.
3. For primary Y-axis labels:
- if neither the card-wide `decimals` nor `y_axis.primary.decimals` is defined - a default presentation is used;
- if the card-wide `decimals` option is defined - this value is used;
- if `y_axis.primary.decimals` is defined - this value is used.
4. For secondary Y-axis labels:
- if neither the card-wide `decimals` nor `y_axis.secondary.decimals` is defined - a default presentation is used;
- if the card-wide `decimals` option is defined - this value is used;
- if `y_axis.secondary.decimals` is defined - this value is used.
  
A "default presentation" refers to a default look in HA:
1. For a state value (also for extrema & average): if accuracy settings are defined for an entity - these settings are used, otherwise some default HA settings (depend on many factors incl. a `device_class`; for template sensors - a user-defined accuracy set in jinja templates is used).
2. For an attribute value (also for extrema & average): default HA settings are used (for template sensors - a user-defined accuracy set in jinja templates is used).
3. For Y-axis labels, [static values](#static-lines): "maximum 2 decimals" accuracy is used.
And for all values, HA number format settings (like `xxxx.xx` or `x xxx.x` or `x,xxx.x`) are used.


### Names with area

A `name` - the card's own or an entity's - may also be a list of name items, the same ones Home Assistant's own cards use: `area`, `floor`, `device`, `entity` and `text`. Home Assistant composes the name, so it follows renames. Useful where a graph shows entities from several rooms whose devices share a name:

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.taklampe_badet_power
    name: [{type: area}, {type: device}]
  - entity: sensor.taklampe_kjokken_power
    name: [{type: area}, {type: device}]
```

Needs Home Assistant 2025.11 or later; older versions show the friendly name, and 2025.10 does not understand name items. Set it in YAML: the visual editor shows it read-only.

### Templated names

A `name` - the card's own or an entity's - may be a Jinja template. Home Assistant renders it and pushes a new result whenever anything the template reads changes, so the name follows the state rather than the config:

```yaml
type: custom:mini-graph-card
name: "{{ area_name('climate.living_room') }} {{ state_attr('climate.living_room', 'hvac_action') }}"
entities:
  - sensor.living_room_temperature
```

So renaming the thermostat renames the card, and a card can be named after something it does not graph. A name can also carry a value:

```yaml
name: "Power - {{ states('sensor.electricity_price') }} øre/kWh"
```

The name is blank until the first result arrives, so raw Jinja is never shown. A template that will not render logs the reason to the console and leaves the name empty.

Anything without `{{` or `{%` is used exactly as written, so existing names are unaffected.

> **With [lovelace_gen](https://github.com/thomasloven/hass-config/wiki/lovelace_gen)**, wrap the template in `{% raw %}` … `{% endraw %}` - it renders Jinja itself, before the card ever sees the config, so an unprotected template is gone by then. Passing one as an include argument needs no fence: lovelace_gen does not look for delimiters inside a Jinja string literal, and it does not re-render what it substitutes.

### Duration format

`format: duration` writes a value as `[h:]mm:ss` instead of as a number - the hours group only appears when there is one, so a 9.11 minute commute reads `9:07` and a 128.5 second rowing pace reads `2:09`.

The value is converted from the unit the entity reports (`ms`, `s`, `min`, `h`, `d`; anything else is taken to be seconds), so it works on a sensor in minutes as well as one in seconds. `decimals` sizes the seconds group rather than the whole number - `decimals: 1` gives `2:08.5`. The unit is not drawn, since the `:` groups already carry it.

Set card-wide or per entity, and it applies to the state, extrema, average, hover labels and Y-axis labels alike. Y-axis labels take their unit from the first entity drawn against that axis.

```yaml
type: custom:mini-graph-card
format: duration
decimals: 0
entities:
  - sensor.commute_moving_time    # reports minutes
```

### Custom format for datetime values

By default, the card uses global HA Frontend settings for date & time values. An explicitly defined `datetime_format` option overrides the default format.

Note that the same approach is applied to `hour24` option: if the option is not defined, default settings are used. An explicitly defined `hour24` option overrides the default format.

Here are possible values for the `datetime_format` option:
```
DD/MM/YYYY HH:mm  DD.MM.YYYY HH:mm  DD-MM-YYYY HH:mm
MM/DD/YYYY HH:mm  MM.DD.YYYY HH:mm  MM-DD-YYYY HH:mm
YYYY/MM/DD HH:mm  YYYY.MM.DD HH:mm  YYYY-MM-DD HH:mm
```
where can be used `YYYY` or `YY`, `MM` or `M`, `DD` or `D`, `HH` or `H`.
A singular whitespace must be used to separate date & time formats. Letter case does matter.

Any values which do not match the pattern - lead to a fallback to a "day weekday" format (used as the only and default format till v.0.13).
For clarity, it is recommended to explicitly define a `day_weekday` value in case the legacy "day weekday" format is needed.

### Logarithmic options

Normally gaps between numbers on the graph are equal; the gap between 1 and 2 on the graph is the same as the gap between 100 and 101. The `logarithmic` option applies a [logarithmic transformation](https://en.wikipedia.org/wiki/Log_transformation_(statistics)) to the graph. With `logarithmic`, the graph is scaled by powers of 10, so the gap between 1, 10, 100, etc are equal. This is useful when your values span a wide range. Illuminance, for example, can swing from 1 to 5000 over the course of a day, and without a transformation it's hard to read the smaller values on the graph.

Note that this option rounds up the input to 1 so negative numbers or numbers less than 1 are rendered as 0; this is different from the formal definition of logarithm, where `log(x) < 0` when `x > 0 && x < 1` and $\infty$ or `NaN` when `x <= 0`.

### Line styles

A default line style is a "solid line". A style should be defined in a format used for a standard CSS `stroke-dasharray` property. Examples: `10,10` (dashes), `20,10` (long dashes); see cards examples [below](#custom-styles-for-line-graphs). It is better to use along with a `line_width` option.
Warning: the `line_style` option is not accounted if `animation: true` option is set.

### Baseline

The `baseline` option sets where a line graph's fill ends and where bars grow
from. By default both use the bottom edge of the graph.

- **Line graph with a fill:** the area between the line and the baseline is
  filled, so a value near some level, or one that can be both positive and
  negative, shows its deviation from it.
- **Bar graph:** bars grow up from the baseline for values above it and down
  for values below it. With `baseline: 0` a negative value reads as negative,
  instead of as a short bar rising from the bottom of the axis.

`baseline` can also be set on an entity, for that entity's line or bars.

It used to be called `fill_baseline`, when it only applied to the fill. The old
name still works: it is migrated with a warning in the browser console, and
when both are set, `baseline` wins.

See examples [below](#custom-baseline).


### Lines and bars together

An entity's own `graph` draws it as a line or as bars whatever the card's
`show.graph` says - say, hourly energy as bars with the outdoor temperature as
a line over them, on its own axis:

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.energy_hourly
    graph: bar
    aggregate_func: max
  - entity: sensor.outdoor_temperature
    graph: line
    y_axis: secondary
hours_to_show: 24
group_by: hour
show:
  labels: true
  labels_secondary: true
```

The line's points sit at the centres of the bars, so each hour's value lines
up with its bar, and the line is drawn over the bars. Hovering picks whichever
is closer to the cursor - the bar's top or the line's point.

### Range bars

`graph: range` draws each period as a bar from a low to a high value, with a
marker line across it. On its own it spans each period's lowest to highest
reading, marked at the value `aggregate_func` gives (the average by default) -
a temperature's daily spread:

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.outdoor_temperature
    graph: range
hours_to_show: 168
group_by: date
points_per_hour: 0.0417  # one per day
```

`range` says where the low, the high and the marker come from. Each is either
a function of the entity's own readings in the period - `min`, `max`, `avg`,
`median`, `first` or `last` - or another entity, read with `last` unless you
give it an `aggregate`. `marker: false` draws no marker.

| Name | Default | Description |
|------|---------|-------------|
| low | `min` | The bottom of each bar: a function, an entity id, or `{ entity, aggregate, color_thresholds }` - each key optional; without `entity` it reads the card's own.
| high | `max` | The top of each bar, the same way.
| marker | `aggregate_func` | The marker line, the same way; `false` for none.
| gaps | `true` | Leave a period empty when none of the entities changed in it. With `false` the last value is repeated, as lines and bars do.
| color_by | `value` | What [`color_thresholds`](#line-color-object) colour a bar by: `value` (its marker, else its high), `low`, `high`, `marker`; `span` - along its length, each part in the colour of the value it covers; or `ends` - from the colour of its low to that of its high, each judged by its own part's `color_thresholds`.

A heart rate from its daily minimum to maximum, marked at the resting rate:

```yaml
entities:
  - entity: sensor.max_heart_rate
    name: Heart rate
    graph: range
    range:
      low: sensor.min_heart_rate
      high: last
      marker: sensor.resting_heart_rate
```

A temperature's daily spread, blue for every day it froze, by its low:

```yaml
entities:
  - entity: sensor.outdoor_temperature
    graph: range
    range:
      color_by: low
color_thresholds:
  - value: -50
    color: '#3584e4'
  - value: 0
    color: '#e66100'
color_thresholds_transition: hard
```

With `color_by: span` a day that crossed 0 is blue below it & orange above.

A part's own `color_thresholds` judge that part only, so the two ends of a
bar can have different limits - a blood pressure is high from a diastolic of
80, but from a systolic of 120. With `color_by: ends` a bar goes from its low
end's colour to its high end's: red at the bottom for a high diastolic, red at
the top for a high systolic, all green when neither is:

```yaml
entities:
  - entity: sensor.blood_pressure_systolic
    graph: range
    range:
      color_by: ends
      marker: false
      low:
        entity: sensor.blood_pressure_diastolic
        color_thresholds:
          - { value: 0, color: '#26a269' }
          - { value: 80, color: '#c01c28' }
      high:
        entity: sensor.blood_pressure_systolic
        aggregate: last
        color_thresholds:
          - { value: 0, color: '#26a269' }
          - { value: 120, color: '#c01c28' }
color_thresholds_transition: hard
```

A blood pressure, from diastolic to systolic, with no marker. Gaps leave the
days without a measurement empty, rather than repeating the last one:

```yaml
entities:
  - entity: sensor.blood_pressure_systolic
    name: Blood pressure
    graph: range
    range:
      low: sensor.blood_pressure_diastolic
      high: last
      marker: false
```

- The entity on the `entity` line owns the bar: its name, colour, legend and
  state. The other entities are fetched along with it and need not be in the
  card.
- A period's own `min` & `max` include the value held when it began: Home
  Assistant keeps a state until the next one, so that value was there too.
- With [`statistics`](#statistics), `min` & `max` read the statistics' own
  minimum & maximum - an hourly mean would hide the peaks. The other entities
  are read from their statistics as well, so a blood pressure can be shown
  for longer than the recorder keeps its history.
- Gaps go by changes, not by rows: a restart, or a sensor coming back from
  `unavailable`, writes the same value again, and statistics have a row for
  every period whether anything was measured or not. A statistics row whose
  minimum differs from its maximum is a change. A measurement which repeats
  the last value exactly cannot be told from no measurement.
- `first` & `last` read a statistics row at the value it ended at: in the hour
  a value changed, the row's mean mixes the old one & the new one.
- Hovering shows the span as `low – high`, with the marker beside the time.
- With gaps, as the only graph on a card but static values, the bars are laid out by the
  measurements rather than in a slot per period: each sits at the time of its
  period, all as wide as the closest two allow - 1 px apart there - and at
  least 2 px wide. A missed measurement shows as a wider gap.
  Only the measured periods are drawn, so the limit of 96 bars does not apply:
  `group_by: date` over half a year keeps a bar per day measured in.
- [Static values](#static-lines) can mark limits beside them - say, dashed
  lines at 80 & 120 for a blood pressure - without changing the layout.
- Range bars take a bar's place, so they work with `bar_spacing`,
  [lines and bars together](#lines-and-bars-together) and
  [opposing graphs](#opposing-graphs). `baseline`, `fill` and `smoothing` do
  not apply to them.

### Trend

`trend` draws a trend line behind an entity's line: a moving average of its
readings, faint and twice as wide, in the entity's colour. Under the state it
shows the slope of the period - the least-squares line through the readings
in the window - as a change per week, say `↘ -0,3 kg/week`.

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.weight
    trend: true
hours_to_show: 720
group_by: date
aggregate_func: last
```

| Name | Default | Description |
|------|---------|-------------|
| days | `auto` | How wide the moving average is, in days. `auto` takes a sixth of the graph's length, from 2 to 30 days: about 5 days for a month, 30 for half a year.
| slope | `week` | The period the slope is given per: `day`, `week` or `month`; `false` for none.

- The average is centred: each point is the mean of the readings half the
  window before it and half after, so it follows the readings without lagging
  them, the way a sensor averaging the last 7 days does. At the newest end
  there are only older readings to average.
- The slope is shown under the state of the card's first entity, when nothing
  is hovered. Its period is named in the user's language.
- The theme variable `mcg-trend-opacity` sets how faint the line is.

### Opposing graphs

Two series drawn against each other from one zero line - download upwards,
upload downwards - take an inverted secondary axis and a fixed zero position:

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.router_download
  - entity: sensor.router_upload
    y_axis: secondary
    show_state: true
show:
  labels: true
  labels_secondary: true
y_axis:
  zero_position: 0.6
  primary:
    labels: [max, zero]
  secondary:
    invert: true
    labels: [max]
```

As bars (`show: {graph: bar}`), with one entity on each axis, each period's
two bars share one column, one above the zero line and one below. With more
entities they stand side by side, as usual; a `bar_spacing` you set yourself
always applies.

The download fills the top 60% of the graph and the upload hangs below it,
and bars or fill grow from the shared zero line in both directions. With the
same unit on both, they share one scale, so a small upload looks small next to
a large download; `y_axis.same_scale: false` gives each its own. Without `zero_position` each axis would put its own 0 at its own
edge, so the two zero lines would not meet.

### Graphs order

Note: this section only applies to line graphs & stacked bars graphs (with `bar_spacing: -1`).

For each entity/[static value](#static-lines), a `line` graph consists of 3 basic parts: a "line" part (curve), a "fill" part (if displaying a fill is configured), a "points" part (if displaying points is configured).

By default, graphs are shown in the following order:
1. All "fill" parts are shown (if configured).
2. All "line" parts are shown.
3. All "points" parts are shown (if configured).

Within each category, parts are shown in the following order:
1. First, a part for the 1st entity/static value in the `entities` list is processed.
2. Last, a part for the last entity/static value in the `entities` list is processed.

I.e. the last entity's/static value's graph will be shown as topmost.

This can be altered by setting a `graph_order` option: `direct` (default) stands for the described default order, `reversed` stands for "1st entity's/static value's graph is topmost".

Similarly for stacked bars graphs (when `bar_spacing: -1`): by default (or with `graph_order: direct`), bars for each point are processed in the following order:
1. First, a bar for the 1st entity/static value in the `entities` list is processed.
2. Last, a bar for the last entity/static value in the `entities` list is processed.

With `graph_order: reversed`, bars for the 1st entity/static value become topmost.

### Supported color formats
A color can be given as:
- a name: `red`
- hex, in quotes: `'#ff0000'`, or with opacity `'#ff000055'`
- `rgb(255, 0, 0)`, or with opacity `rgba(255, 0, 0, 0.2)`
- a theme variable: `var(--primary-text-color)`, `var(--red-color)`

### Theme variables
The following theme variables can be set in your HA theme to customize the appearance of the card.

| Name | Default | Description |
|------|:-------:|-------------|
| mcg-title-letter-spacing |  | Letter spacing of the card title (`name` option).
| mcg-title-font-weight | 500 | Font weight of the card title.
| mcg-grid-color | var(--divider-color) | Colour of the [grid lines](#grid-lines).
| mcg-grid-major-color | var(--secondary-text-color) | Colour of the full grid lines where `minor` ones are drawn between them.
| mcg-inactive-opacity | 0.2 | Opacity of the lines/bars of the entities which are not the one being hovered, see [Hovering](#hovering). Set to `0` to hide them entirely.
| mcg-label-axis-opacity | 0.75 | Opacity of the Y-axis labels.
| mcg-label-static-opacity | 0.75 | Opacity of the static values' labels.
| mcg-label-axis-border-radius | 1em | Border radius of the Y-axis labels.
| mcg-label-static-border-radius | 1em | Border radius of the static values' labels.
| mcg-bar-seam-width | 0.5px | Width of the seam drawn between bars when `bar_spacing: 0`.
| mcg-bar-seam-opacity | 0.3 | Opacity of that seam, which is drawn in the card's background colour.
| mcg-trend-opacity | 0.6 | Opacity of a [trend](#trend) line.
| mcg-range-opacity | 0.4 | Opacity of a [range bar](#range-bars)'s span; its marker is drawn in full colour.
| mcg-range-marker-width | 2px | Width of a range bar's marker line.



### Example usage

#### Single entity card

![Single entity card](https://user-images.githubusercontent.com/457678/52009150-884d2500-24d2-11e9-9f2b-2981210d3897.png)

```yaml
type: custom:mini-graph-card
entities:
 - sensor.illumination
```

#### Alternative style

![Alternative style](https://user-images.githubusercontent.com/457678/52009161-8daa6f80-24d2-11e9-8678-47658a181615.png)

```yaml
type: custom:mini-graph-card
entities:
 - sensor.illumination
align_icon: left
align_state: center
show:
  fill: false
```

#### Multiple entities card

![Multiple entities card](https://user-images.githubusercontent.com/457678/52009165-900cc980-24d2-11e9-8cc6-c77de58465b5.png)

```yaml
type: custom:mini-graph-card
name: SERVER
icon: mdi:server
entities:
  - entity: sensor.server_total
    name: TOTAL
  - sensor.server_sent
  - sensor.server_received
```

#### Bar chart card

![Bar chart card](https://user-images.githubusercontent.com/457678/52970286-985e7300-33b3-11e9-89bc-1278c4e2ecf2.png)

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.energy_consumption
name: ENERGY CONSUMPTION
show:
  graph: bar
```

#### Bar spacing

Custom `bar_spacing` & `bar_spacing_group`:

<img width="476" height="305" alt="image" src="https://github.com/user-attachments/assets/0f0bd87b-13d0-4237-b8ab-0c457d3df1d5" />

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.ac68u_cpu_usage
    state_adaptive_color: true
  - entity: sensor.system_monitor_processor_use
    show_state: true
    state_adaptive_color: true
hours_to_show: 0.75
points_per_hour: 60
height: 200
smoothing: false
aggregate_func: last
bar_spacing: 1
bar_spacing_group: 4
show:
  graph: bar
  icon: false
  name: false
```
Placing bars on each other with `bar_spacing: -1`:

<img width="485" height="311" alt="image" src="https://github.com/user-attachments/assets/8fd8bdae-cd0e-4519-860c-b0bf54e824f4" />

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.ac68u_cpu_usage
    state_adaptive_color: true
  - entity: sensor.system_monitor_processor_use
    show_state: true
    state_adaptive_color: true
hours_to_show: 0.75
points_per_hour: 60
height: 200
smoothing: false
aggregate_func: last
bar_spacing: -1
show:
  graph: bar
  icon: false
  name: false
```


#### Show data from the past week
![Show data from the past week](https://user-images.githubusercontent.com/457678/52009167-913df680-24d2-11e9-8732-52fc65e3f0d8.png)

Use the `hours_to_show` option to specify how many hours of history the graph should represent.
Use the `points_per_hour` option to specify the accuracy/detail of the graph.

```yaml
type: custom:mini-graph-card
entities:
  - sensor.living_room_temp
name: LIVING ROOM
hours_to_show: 168
points_per_hour: 0.25
```

#### Graph only card
Use the `show` option to show/hide UI elements.

<img width="482" height="127" alt="image" src="https://github.com/user-attachments/assets/95196d3b-4de9-49a1-ae88-72bf19b3f3d2" />

```yaml
type: custom:mini-graph-card
entities:
  - sensor.humidity
show:
  icon: false
  name: false
  state: false
```

#### Horizontally stacked cards
You can stack cards horizontally by using one or more `horizontal-stack(s)`.

![Horizontally stacked cards](https://user-images.githubusercontent.com/457678/52009171-926f2380-24d2-11e9-9dd4-28f010608858.png)

```yaml
type: horizontal-stack
cards:
  - type: custom:mini-graph-card
    entities:
      - sensor.humidity
    line_color: blue
    line_width: 8
    font_size: 75
  - type: custom:mini-graph-card
    entities:
      - sensor.illumination
    line_color: '#e74c3c'
    line_width: 8
    font_size: 75
  - type: custom:mini-graph-card
    entities:
      - sensor.temperature
    line_color: var(--accent-color)
    line_width: 8
    font_size: 75
```

#### Dynamic line color
Have the graph change line color dynamically.

![Dynamic line color](https://user-images.githubusercontent.com/457678/52573150-cbd05900-2e19-11e9-9e01-740753169093.png)

```yaml
type: custom:mini-graph-card
entities:
  - sensor.sensor_temperature
show:
  labels: true
color_thresholds:
  - value: 20
    color: "#f39c12"
  - value: 21
    color: "#d35400"
  - value: 21.5
    color: "#c0392b"
```

#### Alternate Y-axis
Have one or more series plot on a separate Y-axis, which appears on the right side of the graph. This example also
shows turning off the line, points and legend.

![Alternate Y-axis](https://user-images.githubusercontent.com/373079/60764115-63cf2780-a0c6-11e9-8b9a-97fc47161180.png)

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.verandah
    name: Verandah
  - entity: sensor.lounge
    name: Lounge
  - entity: sensor.kitchen
    name: Kitchen
  - color: gray
    entity: input_number.nighttime
    name: Night
    show_line: false
    show_points: false
    show_legend: false
    y_axis: secondary
show:
  labels: true
  labels_secondary: true
```

#### Custom styles for line graphs

Set a custom line style globally for a whole card or per-entity:

<img width="478" height="221" alt="image" src="https://github.com/user-attachments/assets/daafee31-dec7-42bf-afa4-a3393755fbae" />

```
type: custom:mini-graph-card
entities:
  - entity: sensor.xiaomi_cg_1_temperature
line_style: 20,10
```

<img width="485" height="259" alt="image" src="https://github.com/user-attachments/assets/ce67cc56-b7eb-448f-aa7f-1ad48f3a65e1" />

```
type: custom:mini-graph-card
entities:
  - entity: sensor.xiaomi_cg_1_temperature
    line_style: 20,10
  - entity: sensor.xiaomi_cg_2_temperature
    line_style: 6,6
```

#### Displaying static lines

Example with a threshold line:

<img width="485" height="257" alt="image" src="https://github.com/user-attachments/assets/7d668913-1811-48e8-9a24-d6bed93f7ee9" />

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.system_monitor_processor_use
  - static_value: 50
    name: Threshold
    unit: "%"
    show_legend_state: true
    show_state: false
    show_points: false
    show_fill: false
    line_width: 1
    line_style: 4,7
    color: red
lower_bound: ~0
show:
  labels: true
```

Example with a zeroth X-axis:

<img width="480" height="219" alt="image" src="https://github.com/user-attachments/assets/2fe260f2-439c-4652-b817-feec461cbee8" />

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.temperature
  - static_value: 0
    show_state: false
    show_points: false
    show_fill: false
    show_legend: false
    line_width: 1
    color: grey
show:
  labels: true
```

Example with a static line which is not hidden when a point of a line of another entity selected:

<img width="481" height="353" alt="изображение" src="https://github.com/user-attachments/assets/bc11d3c1-c557-46e0-afe9-b7d2e17b35be" />

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.system_monitor_processor_use
    line_width: 4
  - static_value: 50
    name: Threshold
    unit: "%"
    show_legend_state: true
    show_state: false
    show_points: false
    line_width: 1
    line_style: 4,7
    color: red
    show_static_inactive: true
lower_bound: ~0
points_per_hour: 60
hours_to_show: 3
height: 200
show:
  labels: true
  fill: false
```

#### Custom baseline

Baseline is set to 0:

<img width="497" height="217" alt="изображение" src="https://github.com/user-attachments/assets/c755d398-bbe8-435a-8571-ee4947483b56" />

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.xxx
baseline: 0
show:
  labels: true
```

Individual baselines for entities (along with displaying static lines):

<img width="498" height="264" alt="изображение" src="https://github.com/user-attachments/assets/43a39c0b-4ca2-40ad-8443-2e8821aa987b" />

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.xiaomi_cg_1_co2
    baseline: 660
    color: orange
    name: Room 1
  - static_value: 660
    show_fill: false
    line_width: 1
    color: orange
    show_legend: false
  - entity: sensor.xiaomi_cg_2_co2
    baseline: 740
    color: green
    name: Room 2
  - static_value: 740
    show_fill: false
    line_width: 1
    color: green
    show_legend: false
height: 200
show:
  static_value_labels: left
  name: false
  icon: false
  state: false
```

#### Grouping by date

![mini_energy_daily](https://user-images.githubusercontent.com/8268674/66688605-3ffc1e80-ec7f-11e9-872e-935870a542f3.png)

You can group values by date, this way you can visualize for example daily energy consumption.

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.energy_daily
name: Energy consumption
hours_to_show: 168
aggregate_func: max
group_by: date
show:
  graph: bar
```

#### Data aggregation functions
You can decide how values are aggregated for points on graph. Example how to display min, max, avg temperature per day
from last week.

![mini_temperature_aggregate_daily](https://user-images.githubusercontent.com/8268674/66688610-44c0d280-ec7f-11e9-86c2-a728da239dab.png)

```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.outside_temp
    aggregate_func: max
    name: Max
    color: "#e74c3c"
  - entity: sensor.outside_temp
    aggregate_func: min
    name: Min
  - entity: sensor.outside_temp
    aggregate_func: avg
    name: Avg
    color: green
name: Temp outside daily (last week)
hours_to_show: 168
group_by: date
```

#### Non-numeric sensor states

![mini_binary_sensor](https://user-images.githubusercontent.com/8268674/66825779-e1ff5d80-ef42-11e9-89eb-673d2ada8d34.png)

You can render non-numeric states by providing state_map config. For example this way you can show data coming from binary sensors.
See [State map object](#state-map-object) for numeric labels, and for a map per entity.

```yaml
type: custom:mini-graph-card
entities:
  - entity: binary_sensor.living_room_motion
    name: Living room
  - entity: binary_sensor.corridor_motion
    name: Corridor
  - entity: binary_sensor.master_bed_motion
    name: Master bed.
    color: green
  - entity: binary_sensor.bedroom_motion
    name: Bedroom
name: Motion last hour
hours_to_show: 1
points_per_hour: 60
update_interval: 30
aggregate_func: max
line_width: 2
smoothing: false
state_map:
  - value: "off"
    label: Clear
  - value: "on"
    label: Detected
```


#### Showing additional info on the card

![изображение](https://user-images.githubusercontent.com/71872483/170584118-ef826b60-dce3-42ec-a005-0f467616cd37.png)

It is possible to show a state without displaying a graph for a sensor.
Imagine there are two CO-2 sensors & one humidity sensor; graphs are displayed for the CO-2 only, and the humidity is shown as a state only.
```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.xiaomi_cg_1_humidity
    show_state: true
    show_graph: false
  - entity: sensor.xiaomi_cg_1_co2
    color: green
    show_state: false
    name: CO2-1
  - entity: sensor.xiaomi_cg_2_co2
    color: orange
    show_state: false
    name: CO2-2
name: Humidity
hours_to_show: 4
points_per_hour: 60
show:
  name: true
  legend: true
  icon: false
  labels: true
```
This method may be also used to add a calculated value with it's own `aggregate_func` option.

#### Accessing attributes in complex structures

When using the `attribute` option in the [entities object](#entities-object), you can access data in structured attributes, such as dictionaries and lists.

##### Accessing dictionary attributes
Suppose you have data stored inside a *dictionary* attribute named `dict_attribute`
```yaml
dict_attribute:
  value_1: 53
  value_2: 64
  value_3: 72
```
Such data should be addressed as `dict_attribute.sub_attribute`:
```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.testing_object_data
    attribute: dict_attribute.value_1
    name: value_1 from dictionary attribute
```
![image](https://github.com/ildar170975/mini-graph-card/assets/71872483/0549afd5-901e-4e86-a144-edc4cd207440)

##### Accessing list attributes

Suppose you have data stored inside a *list* attribute named `list_attribute`:
```yaml
list_attribute:
  - value_1: 67
    value_2: 65
    value_3: 93
  - value_1: 134
    value_2: 130
    value_3: 186
  - value_1: 201
    value_2: 195
    value_3: 279
```
Such data should be addressed as `list_attribute.index.sub_attribute`:
```yaml
type: custom:mini-graph-card
entities:
  - entity: sensor.testing_object_data_list
    attribute: list_attribute.0.value_1
    name: value_1 from first element of list attribute
```
![image](https://github.com/ildar170975/mini-graph-card/assets/71872483/eebd0cea-da93-4bf5-97a1-118edd2a9c5e)

## Development

1. Clone this repository into your `config/www` folder using git:

```console
$ git clone https://github.com/kalkih/mini-graph-card.git
```

2. Add a reference to the card in your `ui-lovelace.yaml`:

```yaml
resources:
  - url: /local/mini-graph-card/dist/mini-graph-card-bundle.js
    type: module
```

### Instructions

*Requires `nodejs` & `npm`.*

1. Move into the `mini-graph-card` repo, checkout the *dev* branch & install dependencies:
```console
$ cd mini-graph-card && git checkout dev && npm install
```

2. Make changes to the source code.

3. Build the source by running:
```console
$ npm run build
```

4. Refresh the browser to see changes.

    *Make sure cache is cleared or disabled.*

5. *(Optional)* Watch the source and automatically rebuild on save:
```console
$ npm run watch
```

*The new `mini-graph-card-bundle.js` will be build and ready inside `/dist`.*

Note that the `dev` branch is the most up-to-date and matches our beta releases.

Please refer to the [Contribution Guidelines](./CONTRIBUTING.md) if you're interested in contributing to the project. (And thanks for considering!)

## Getting errors?
Make sure you have `javascript_version: latest` in your `configuration.yaml` under `frontend:`.

Make sure you have the latest versions of `mini-graph-card.js` & `mini-graph-lib.js`.

If you have issues after updating the card, try clearing your browser cache.

If you have issues displaying the card in older browsers, try changing `type: module` to `type: js` at the card reference in `ui-lovelace.yaml`.

## License
This project is under the MIT license.
