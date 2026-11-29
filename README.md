# karazuri for Obsidian

The karazuri color theme for [Obsidian](https://obsidian.md).

[View the palette](https://karazuri.github.io/palette/)

![karazuri in Obsidian, Umi on the left and Kami on the right](screenshot.png)

It follows Obsidian's light and dark setting. Dark mode uses Umi by default and can use Yoru instead. Light mode uses Kami. The theme changes colors only, so Obsidian's layout, fonts and spacing stay the same.

## Variants

| Variant | Mode | Background | Description |
|---|---|---|---|
| Umi (sea) | Dark | `#1A1A22` | Cool tones. The default dark variant. |
| Yoru (night) | Dark | `#161514` | Darker and warmer than Umi. |
| Kami (paper) | Light | `#D2CCBC` | A paper-colored background at about 60% brightness. |

## How to use

### From Obsidian

Not listed yet. Once karazuri is in Obsidian's community themes, open **Settings → Appearance**, select **Manage** next to **Themes**, search for **karazuri**, and choose **Install and use**.

### From this repository

1. In your vault, create the folder `.obsidian/themes/karazuri`. The `.obsidian` folder is hidden in most file managers.
2. Copy `theme.css` and `manifest.json` into it.

   ```sh
   mkdir -p /path/to/vault/.obsidian/themes/karazuri
   cp theme.css manifest.json /path/to/vault/.obsidian/themes/karazuri/
   ```

3. In Obsidian, open **Settings → Appearance**, reload the themes list if you need to, and select **karazuri** under **Themes**.

Set **Base color scheme** under **Settings → Appearance** to **Dark**, **Light** or **Adapt to system**.

### Using Yoru

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) community plugin. Open **Settings → Style Settings → karazuri** and set **Dark variant** to **Yoru**.

## Colors

The theme sets Obsidian's own color variables, so plugins and CSS snippets that use them follow karazuri. Code blocks use the same syntax colors as the other karazuri ports. Headings go from blue (H1) through purple, teal, green and yellow to orange (H6).

## Regenerating the theme

`theme.css` and `manifest.json` are generated from `palette.json` in [karazuri/palette](https://github.com/karazuri/palette). Make color changes in the palette repository and regenerate the files with the following command.

```sh
python3 ../palette/scripts/build.py obsidian --out .
```

Run the command from this repository with the palette repository cloned next to it. `README.md` and `LICENSE` are written by hand.

## License

MIT
