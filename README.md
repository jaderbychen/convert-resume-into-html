# convert-resume-into-html

A [Claude Code](https://claude.com/claude-code) slash command that converts a resume **PDF** or **DOCX** into a clean, single-file HTML page that faithfully reproduces the layout and formatting of the original — fonts, bold/italic, two-column entry headers, section-header rules, and bullet wrapping.

Built primarily for the **Haas / MBA single-page template**, but it adapts to other resume styles as well.

## What it does

- Reads a PDF natively (Claude can parse PDFs) or extracts text from a DOCX via `textutil`.
- Detects the source's embedded fonts and page geometry.
- Generates a self-contained `.html` file (no external CSS, no JS) saved next to the source.
- Output is **A4-sized**, print-friendly, and renders well in the browser.

## Install

Drop the skill into your Claude Code commands directory:

```bash
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/convert-resume-into-html.md \
  https://raw.githubusercontent.com/jaderbychen/convert-resume-into-html/main/convert-resume-into-html.md
```

Or clone the repo and copy the file:

```bash
git clone https://github.com/jaderbychen/convert-resume-into-html.git
cp convert-resume-into-html/convert-resume-into-html.md ~/.claude/commands/
```

## Use

Inside Claude Code:

```
/convert-resume-into-html /path/to/your/resume.pdf
```

or

```
/convert-resume-into-html /path/to/your/resume.docx
```

The HTML file is written to the same directory as the input, with the same base filename. For example, `resume.pdf` → `resume.html`.

## Defaults

- **Font**: `Times New Roman` for the entire document (override the skill if you'd prefer to match the source font).
- **Page size**: A4 with `padding: 6mm 9.5mm 12.7mm` (small top margin, wide content window).
- **Section headers**: double horizontal rules (line above and below the uppercase header), centered.
- **Two-column entry rows**: company/school on the left, date right-aligned.
- **Location**: appears right after the school/company name, unbolded and italicized.

See [`convert-resume-into-html.md`](./convert-resume-into-html.md) for the full skill definition.

## Example

[`example.html`](./example.html) shows what the generated output looks like for a fictional candidate.

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI installed.
- macOS (`textutil` is used for DOCX extraction). On Linux, replace the DOCX step with `pandoc -f docx -t plain "<path>"`.

## License

[MIT](./LICENSE)
