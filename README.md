# Cheatsheet Exporter

Export your Obsidian note as a dense cheat sheet PDF for exams, made for college and university students.

![An Obsidian note exported as a two-page cheat sheet](docs/banner-dark.png)

## Features

- Supports **A4 / US Letter** paper size
- Customize number of **columns**, **font size**, **single or double-sided**, and more
- **Auto recommend** picks the right formatting to fit your cheat sheet
- **Warning** if formulas or tables are too wide
- **Advanced settings**: column dividers, greyscale, compact formatting, and more

## [Short Demo](https://youtu.be/6KE7icNV5ho)

## How to use

1. Install the plugin and **Enable** it under **Settings → Community plugins**.
2. Open the note you want to export. It has to be the note that is currently open.
3. Open the command palette with `Ctrl + P` on Windows or `Cmd + P` on macOS, then search for and run **Cheatsheet Exporter: Export current note as cheat sheet**.

   ![Command palette](docs/run_command.png)

4. Pick your paper (A4 or US Letter), whether your exam allows one side or both, then the orientation and columns per side.
5. Adjust the font size until it fits, or press **Auto recommend** to fill in the orientation, columns and font that allow the largest font with nothing cut off, on the paper and sides you chose. It goes up to 10 pt and avoids columns too thin for about 40 characters per line. This could take a few seconds for large notes. I recommend at least 6 pt, otherwise the words are barely visible when printed.
6. Press **Export** and choose where to save the PDF. The save dialog starts next to your note, named `<note name> - cheatsheet.pdf`. The PDF then opens in your default PDF app.

## Printing

- The page prints **white** to save ink. Highlights, code and callouts keep their colours.
- Under **Advanced options**:
  - **Print theme background** keeps your theme's page colour.
  - **Greyscale** prints every colour as a shade of grey.
  - **Column dividers** draws a thin line between columns.

## If your note doesn't fit

The plugin warns you but never changes your content to make it fit:

- A note too long for one sheet, or one side when single-sided, still exports in full, and the notice says how many sides it needs.
- Formulas or tables wider than their column get cut off on paper, and the dialog and notice say how many. Open **Show where** under the warning to see the closest heading and the start of each one. **Use fewer columns or a smaller font**, or rewrite the few that don't fit.
- **Force compact spacing**, on by default under **Advanced options**, removes the margins and padding your theme adds, which often saves a lot of space, depending on your Obsidian theme and custom styling.

## Tips

- Start with **Auto recommend**, which picks the largest font that fits while keeping columns readable.
- Keep **Force compact spacing** on before lowering the font.
- More columns make lines narrower, which suits short lines but not wide formulas or tables.
- At 6 pt, keep the note under about **18,000 characters**.
- Split long formulas across lines with `aligned`.
- In thin columns, keep tables to **2 columns**. Turn wider tables into headings with bullets.
- In thin columns, enlarge images by giving them a width, like `![[diagram.png|800]]` for the full column.
- Avoid deeply nested bullet points, since each level takes up column width.
- Use **H4 headings** or bold text instead of H1 and H2.
- Keep code lines short if your theme doesn't wrap code blocks.

## Compatibility and privacy

Desktop only, because PDF export uses Electron. It has been tested on Windows.

The plugin makes no network requests and has no accounts, ads or telemetry. It reads the note you export and writes the PDF where you choose in the save dialog. That can be outside your vault, and it's the only file the plugin writes there. It never reads files outside your vault.

## Contributing

Want to request a feature? Submit a [GitHub issue](https://github.com/Legalunicorn/obsidian-cheatsheet-exporter/issues).

## License

[MIT](LICENSE). The bundled libraries, including [pdf-lib](https://github.com/cantoo-scribe/pdf-lib), are listed with their licences in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
