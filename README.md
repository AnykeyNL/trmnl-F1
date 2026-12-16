# F1 Season Countdown for TRMNL

A TRMNL plugin that counts the days until the next Formula 1 season starts, with a smaller
countdown to the first day of pre-season testing. By default the dates are 6 March 2027 and
11 February 2027, and you can change both in the plugin's settings.

![Full screen on TRMNL OG](docs/full.png)

- **Whole days only.** The count uses calendar days in your account's time zone, so the image
  changes once a day, just after midnight. That keeps e-paper refreshes to a minimum.
- **Start lights.** Five lights come on one by one as the season gets closer: one more every
  20 days, and all five in the final 20 days.
- **No data source.** Everything is worked out in Liquid when the screen renders. There's no
  account to connect, no webhook and no server.
- **Every size.** It has full, half horizontal, half vertical and quadrant layouts, built on
  the TRMNL Framework, so it adapts to TRMNL OG and TRMNL X, in landscape and portrait.

| Half horizontal | Half vertical | Quadrant |
|---|---|---|
| ![](docs/half_horizontal.png) | ![](docs/half_vertical.png) | ![](docs/quadrant.png) |

TRMNL X, landscape and portrait:

![TRMNL X landscape](docs/trmnl-x-landscape.png)
![TRMNL X portrait](docs/trmnl-x-portrait.png)

## Settings

| Field | Default | What it does |
|---|---|---|
| Season start | 2027-03-06 | The big countdown reaches zero at midnight on this day. |
| Season name | 2027 Season | Shown in the full screen title bar. |
| Pre-season testing start | 2027-02-11 | The smaller countdown. |
| Testing label | Pre-season testing | Text above the smaller countdown. |

## Install it on your own TRMNL

1. Run `./bin/build-zip` to create `dist/f1-countdown.zip`.
2. On trmnl.com, go to **Plugins**, open **Private Plugin** and use **Import** to upload the zip.
3. Save the plugin, check the dates, and add it to your device's **Playlist**.

## Publish it as a recipe

1. Import the plugin as above and check it looks right in **Edit Markup** on each layout.
2. On the plugin's settings page, click the icon next to **Publish plugin?**.
3. Click **Ask trmy** first. It's TRMNL's review bot, and it tests the plugin on TRMNL OG and
   TRMNL X in landscape and portrait. Fix anything it finds, then submit.
4. After a person reviews it, the recipe appears on trmnl.com/recipes. Choose **Unlisted**
   instead if you only want a shareable link.

The public description is the *About This Plugin* field in `src/settings.yml`.

## Layout of this repo

- `src/` holds the plugin in TRMNL's import format (`settings.yml` plus one Liquid file per
  layout, with `shared.liquid` prepended to each). It works with
  [trmnlp](https://github.com/usetrmnl/trmnlp), so `trmnlp serve` gives a live preview.
- `docs/` holds the preview screenshots.

This is an unofficial fan-made plugin and is not affiliated with Formula 1. It uses no official
logos or fonts.
