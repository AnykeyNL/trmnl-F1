# F1 Season Countdown for TRMNL

A TRMNL private plugin with a racing-style countdown to the start of the 2027 Formula 1 season
(6 March 2027), plus a smaller countdown to pre-season testing 1 (11 February 2027).

![Full layout](docs/full.png)

Everything is calculated in the Liquid template each time TRMNL renders the screen, so there is
no server, webhook or data feed to run. The five start lights fill in as the season gets closer:
one more lights up every 20 days, and all five are lit in the final 20 days.

It ships with all four layouts, so it also works inside mashups:

| Half horizontal | Half vertical | Quadrant |
|---|---|---|
| ![](docs/half_horizontal.png) | ![](docs/half_vertical.png) | ![](docs/quadrant.png) |

## Install on your TRMNL

**Option A: import the zip (quickest)**

1. Run `./bin/build-zip` (or download `f1-countdown.zip` from the project files).
2. On trmnl.com go to **Plugins**, search for **Private Plugin**, and use **Import** to upload the zip.
3. Open the new *F1 Season Countdown* plugin and press **Save**.
4. Add it to your device's **Playlist**.

**Option B: paste the markup by hand**

1. On trmnl.com, add a new **Private Plugin** called *F1 Season Countdown*.
2. Set the strategy to **Static** (no data source is needed), and set **Remove bleed margin** to Yes.
3. Save, then click **Edit Markup**. Paste each file from `src/` into the tab with the same name:
   `shared.liquid` into *Shared*, `full.liquid` into *Full*, and so on.
4. Add the plugin to your device's **Playlist**.

The screen shows whole days only. The number is the count of calendar days left in your
account's time zone, so the image only changes once a day, just after midnight. That keeps
e-paper redraws to a minimum.

## Changing the dates

Edit the four `assign` lines at the top of `src/shared.liquid`. Dates count down to midnight in
the time zone set on your TRMNL account.

## Local preview

With [trmnlp](https://github.com/usetrmnl/trmnlp) installed, run `trmnlp serve` in this folder.

The design is an original racing theme and does not use any official Formula 1 logos or fonts.
The headline font is Saira Condensed from Google Fonts.
