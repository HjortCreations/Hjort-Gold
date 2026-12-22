# Hjort Gold for Mainsail

Hjort Gold gives [Mainsail](https://github.com/mainsail-crew/mainsail) a charcoal background, warm gold controls and a small HC monogram. The emergency stop stays red, and temperature curves keep their individual colours.

![Hjort Gold on the Mainsail dashboard, with gold controls and a two-colour temperature plot](screenshot.png)

[Download Hjort Gold 1.0.1 (ZIP)](https://github.com/HjortCreations/Hjort-Gold/releases/download/v1.0.1/Hjort-Gold.zip) · [See the mobile layout](screenshots/mobile.png)

## Install

1. Download and extract the ZIP on your computer. Keep both license files with your local copy.
2. In Mainsail, open **Machine → Config Files** and select the `config` root. Open the file manager’s cog menu and enable **Show Hidden Files**.
3. Open `.theme` or create it if it is missing. If you already have a theme, back it up first. Move old copies of `custom.css`, `sidebar-logo.*` and `favicon-16x16.*` or `favicon-32x32.*` out of the folder. Keep your existing `navi.json` and `default.json`.
4. Upload the three files below directly into `config/.theme/`.
5. In **Interface Settings → UI Settings**, select **Mainsail** as the base theme and **Dark** mode. Reload the page. If the previous theme is still visible, use a hard refresh.

```text
config/
└── .theme/
    ├── custom.css
    ├── sidebar-logo.png
    └── favicon-32x32.svg
```

Mainsail loads these files automatically. You won't see a separate Hjort Gold entry in the built-in theme picker. No printer restart or changes to `printer.cfg` are needed.

If your system manages the `.theme` folder for you, check its update and backup instructions before replacing any files.

## On a phone

Open the navigation drawer to see the full logo. Mainsail may replace the browser tab icon with print progress during a job.

## Remove

Delete the three files listed above, restore any previous theme files and reload Mainsail.

## Compatibility

We checked the dashboard on Mainsail 2.8.0 and 2.19.0 on physical printers. The desktop and mobile previews show Mainsail 2.20.0 with simulated printer data. The theme loads its artwork locally.

## Credits and permissions

Created by [Hjort Creations](https://github.com/HjortCreations). The CSS in `custom.css` is licensed under the [GNU General Public License v3.0](LICENSE) (GPL-3.0-only). The logo and HC monogram have [separate artwork terms](ARTWORK.md).
