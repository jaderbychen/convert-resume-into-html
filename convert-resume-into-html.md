Convert a resume PDF (or DOCX) into a clean, professional HTML page that faithfully reproduces the layout and formatting of the original.

**Usage:** `/convert-resume-into-html <path-to-resume>`

---

## Steps

1. **Read the resume** at `$ARGUMENTS`:
   - If the file extension is `.pdf`: use the Read tool directly (Claude can parse PDFs natively).
   - If the file extension is `.docx`: run `textutil -convert txt -stdout "<path>"` via Bash to extract the plain text, then use that text as the source content. (Do NOT use the Read tool on a `.docx` — it will error on the binary file.)

2. **Detect all fonts and exact page geometry:**

   **For `.docx`:** Run this single command to get body font, size, and margins:
   ```
   python3 -c "
   import zipfile, xml.etree.ElementTree as ET
   ns = {'w': 'http://schemas.openxmlformats.org/wordprocessingml/2006/main'}
   def twip_mm(t): return round(int(t)*25.4/1440, 2)
   with zipfile.ZipFile('<path>') as z:
       with z.open('word/styles.xml') as sf: st = ET.parse(sf)
       with z.open('word/document.xml') as df: dt = ET.parse(df)
   normal = next((s for s in st.findall('.//w:style', ns)
                  if (s.find('w:name',ns) is not None and
                      s.find('w:name',ns).get('{http://schemas.openxmlformats.org/wordprocessingml/2006/main}val')=='Normal')), None)
   rf = normal.find('.//w:rFonts', ns) if normal else None
   font = rf.get('{http://schemas.openxmlformats.org/wordprocessingml/2006/main}ascii','Calibri') if rf else 'Calibri'
   sz = normal.find('.//w:sz', ns) if normal else None
   pt = int(sz.get('{http://schemas.openxmlformats.org/wordprocessingml/2006/main}val','22'))//2 if sz else 11
   sect = dt.find('.//w:sectPr', ns)
   pgSz = sect.find('w:pgSz', ns); pgMar = sect.find('w:pgMar', ns)
   pw = twip_mm(pgSz.get('{http://schemas.openxmlformats.org/wordprocessingml/2006/main}w')) if pgSz else 215.9
   ml = twip_mm(pgMar.get('{http://schemas.openxmlformats.org/wordprocessingml/2006/main}left')) if pgMar else 19.05
   mr = twip_mm(pgMar.get('{http://schemas.openxmlformats.org/wordprocessingml/2006/main}right')) if pgMar else 19.05
   mt = twip_mm(pgMar.get('{http://schemas.openxmlformats.org/wordprocessingml/2006/main}top')) if pgMar else 12.7
   content_w = round(pw - ml - mr, 2)
   pad_side = round((210 - content_w) / 2, 2)
   print(f'body_font={font} pt={pt} pad_side={pad_side}mm pad_top={mt}mm')
   "
   ```

   **For `.pdf`:** Extract the actual embedded font names with:
   ```
   strings "<path>" | grep -oE "BaseFont /[A-Z]+\+[A-Za-z-]+" | sed 's/BaseFont \///;s/^[A-Z]*+//' | sort -u
   ```
   This lists all fonts. Map them to elements:
   - The **name header** (largest text at top) typically uses a distinct font — often a serif like Garamond or a sans-serif like Arial/Arial-Bold. Identify which by visual inspection.
   - **Body text and bullets** use the main body font (most frequently appearing).
   - **Section headers** (EDUCATION, EXPERIENCE, etc.) typically use the body font in bold.
   - **Role titles** use the body font in italic.

3. **Parse all sections** from the document — name, contact info, education, experience, skills, additional info. Preserve the exact text, dates, bullet hierarchy, bold/italic formatting, and sub-section headers.

4. **Generate a complete HTML file** saved to the same directory with the same base filename but `.html` extension (e.g., `resume.pdf` → `resume.html`). Write it with the Write tool.

   The HTML must:
   - Use a single self-contained file with all CSS inlined in a `<style>` block — no external dependencies.
   - **Body font**: default to `'Times New Roman', Times, serif` regardless of the source font. Use the detected pt size. Add `letter-spacing: -0.01em` to compensate for browsers rendering fonts slightly wider than PDF/Word.
   - **`h1` (name)**: no `font-family` override — inherit Times New Roman from body. Bold, centered, larger pt. No `letter-spacing` override.
   - **`h2` (section headers)**: inherit body font. Set `display: block`, `font-size: <body pt>` (match body — do NOT shrink to 10.5pt), `font-weight: bold`, `text-transform: uppercase`. The Haas/MBA template uses a **double-rule "boxed" style**: a horizontal line *above* AND *below* the centered uppercase header text — `border-top: 1px solid #000; border-bottom: 1px solid #000; padding: 2px 0; text-align: center;`. The simpler single-rule style (`border-bottom` only) is used in some templates (e.g., Bain-style resumes). Use **tight margins**: `margin-top: 3px; margin-bottom: 3px;`. If the name header is all-caps in the source, add `text-transform: uppercase` to `h1` too — do NOT change the text content itself.
   - **A4 page geometry**: `width: 210mm; margin: 0 auto;` and `padding: 6mm 9.5mm 12.7mm;` (top 6mm so the name sits near the top edge, sides 9.5mm for a wide content window, bottom 12.7mm). Add `@page { size: A4; margin: 0; }` and `@media print { body { width: 210mm; margin: 0; padding: 6mm 9.5mm 12.7mm; } }`.
   - **Header block spacing** (very tight): `.header { margin-bottom: 2px; }`, `.header h1 { line-height: 1; margin-top: 0; margin-bottom: 0; }`, `.header .contact { margin: 0; }`.
   - **Body line spacing**: `line-height: 1.15` to match the tight single-spacing of typical resume PDFs/DOCX (DOCX Normal style uses 259/240 ≈ 1.08; 1.15 is the right CSS match).
   - **Bold / italic rules — apply exactly as in the source**:
     - Company/institution names: `<span class="entry-left">` with CSS `font-weight: bold` — do NOT add redundant `<strong>` inside.
     - Education degree titles: CSS class with `font-style: italic; font-weight: bold` (bold italic — e.g. `Calibri-BoldItalic` in the PDF).
     - Experience role/project sub-headers (the italic descriptor line under a company): CSS class with `font-style: italic` only — **not bold**.
     - Role title on the same row as a date (e.g. "Senior Consultant … | Sept 2022"): use `.entry-title` class (italic) for the left span; `font-style: italic` inline style on the right date span.
     - Bullet text: regular weight, no italic — do NOT wrap in `<em>` or `<strong>` unless the source has inline bold/italic within the bullet.
     - Inline bold within a bullet (e.g. "**Skills:**"): use `<strong>` only for the bold portion.
     - Inline italic within a bullet (e.g. "*Project Manager:*"): use `<em>` only for the italic portion.
     - Never double-apply italic: if a CSS class already sets `font-style: italic`, do not also wrap the text in `<em>`.
   - **Underline**: use `text-decoration: underline` on contact hyperlinks. Section header underlines come from `border-bottom` on `h2`, not `text-decoration`.
   - **Two-column entry header rows**: `display: flex; justify-content: space-between;` for company/school on the left and date on the right.
   - **`.entry-right` (the date/location column)**: do NOT set `font-size` — inherit body size so dates like "May 2027" render at the same size as body text. Only set `text-align: right; white-space: nowrap;` (and `font-style: italic` inline when the source italicizes the date).
   - **`<ul>`**: `list-style: disc`, `padding-left: 20px`, `margin-bottom: 3px` per `li`.

5. **Common formatting errors to AVOID**:

   - **Location belongs after the school/company name on the same line, UNBOLDED.** Do NOT put location in the right column, and do NOT bold it. The pattern is:
     ```html
     <div class="entry-header">
       <span class="entry-left"><strong>Company Name,</strong> <span class="loc">City, Country</span></span>
       <span class="entry-right">Jun 2021 – Jul 2025</span>
     </div>
     ```
     with CSS `.loc { font-weight: normal; font-style: italic; }` (italic matches the source rendering for many MBA templates; check the source — sometimes location is plain regular weight, no italic).

   - **Dates/years go on the right-hand side, right-aligned**, in the `.entry-right` span. Never bury dates in the left column.

   - **Content window must be wide enough** that bullets wrap at the same place as the source. If bullets are wrapping more in the HTML than in the PDF, reduce side padding. Prefer a wider text window over generous side margins.

   - **Section headers use double rules** (border-top + border-bottom) for the Haas/MBA template — see step 4.

6. **Report** the path of the generated HTML file.
