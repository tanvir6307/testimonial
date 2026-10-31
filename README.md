# Testimonial Generator - Department of Physics, Jagannath University

A lightweight, fully client-side web app for producing **print-ready B.Sc / M.Sc testimonials**. Faculty fill in a short form and download a **true vector PDF**. The text is stamped directly onto the official certificate template (no images, no blur, small file size).

Everything runs in the browser. There is **no backend, no build step, and no internet requirement** once the files are in place. It even works by double-clicking `index.html`.

---

## Features

- **Vector output** - real, selectable text drawn onto the original certificate PDF. Sharp at any zoom; typical file size ~230 KB (vs. ~1 MB for the old image-based version).
- **Two programs** - separate, pixel-tuned layouts for B.Sc and M.Sc.
- **Custom fonts embedded** - student/parent names render in a calligraphy script; all filled-in values are bold.
- **Offline & self-contained** - the templates and font are embedded as base64 in `assets.js`; the PDF libraries are vendored locally. No CDN or server needed.
- **Keyboard friendly** - `↑` / `↓` / `Enter` move between fields; `Enter` on the last field downloads.
- **Preview or Download** - open the PDF in a new tab, or save it named after the Student ID.

---

## Usage

1. Open **`index.html`**.
2. Choose **Bachelor of Science** or **Master of Science**.
3. Fill in the fields:
   - Sl No
   - Name
   - Father's/Mother's Name
   - Student ID
   - Registration No
   - Session
   - Exam Year
   - Held In
   - CGPA
   - Letter Grade
   - Date
4. Click **Download PDF** (saved as `<StudentID>.pdf`) or **Preview** to view first.

Empty fields are simply left blank on the certificate.

---

## Files

### Required to Run the Site

| File | Purpose |
|--------|--------|
| `index.html` | Landing page for choosing the degree |
| `form.html` | Generator form (reads `?degree=bsc` / `?degree=msc`) |
| `assets.js` | Base64-embedded certificate templates and calligraphy font |
| `pdf-lib.min.js` | PDF creation/editing library (local) |
| `fontkit.umd.min.js` | Custom-font embedding for pdf-lib (local) |
| `logo.png` | University crest shown in the UI |

### Source Files

Only needed to regenerate `assets.js`.

- `BSc Certificate.pdf` - B.Sc certificate template
- `MSc Certificate.pdf` - M.Sc certificate template
- `calligrafy.ttf` - calligraphy font used for names
- Other `.ttf` / `.TTF` files - currently unused

---

## Updating Templates or the Font

The templates and font are embedded in `assets.js`. If a certificate PDF or the name font changes, regenerate the file with Python:

```python
import base64

def b64(fn):
    with open(fn, "rb") as f:
        return base64.b64encode(f.read()).decode()

bsc = b64("BSc Certificate.pdf")
msc = b64("MSc Certificate.pdf")
font = b64("calligrafy.ttf")

with open("assets.js", "w", encoding="utf-8") as f:
    f.write("window.BSC_TEMPLATE_PDF_B64=" + repr(bsc).replace("'", '"') + ";\n")
    f.write("window.MSC_TEMPLATE_PDF_B64=" + repr(msc).replace("'", '"') + ";\n")
    f.write("window.CALLIG_FONT_B64=" + repr(font).replace("'", '"') + ";\n")
```

---

## Adjusting Text Placement

Text positions are stored in the `CONFIGS` object inside `form.html`, with one configuration for each degree.

Coordinates use **PDF points** on a `792 × 612` page with the origin at the **bottom-left** corner (`y` represents the text baseline).

- `align: 'center'` → `cx` defines the horizontal center of the value.
- `align: 'left'` → `x` defines the starting position of the value.
- `font: 'callig'` → calligraphy name font (faux-bolded).
- `font: 'data'` → Times Bold Italic.

To reposition text:

- Increase `y` to move text upward.
- Decrease `y` to move text downward.
- Adjust `cx` or `x` to move text horizontally.

---

## How It Works

`form.html` loads the selected base64 template, embeds `calligrafy.ttf` (subset) together with the built-in Times Bold Italic font via **pdf-lib** and **fontkit**, draws each field at its configured coordinates, and returns the resulting PDF bytes as a downloadable blob.

Because the application edits the original vector PDF rather than rasterizing a canvas, the generated document remains crisp, scalable, and compact.

---

## License / Credits

Internal tool for the Department of Physics, Jagannath University.

Built with:

- [pdf-lib](https://pdf-lib.js.org/)
- [fontkit](https://github.com/foliojs/fontkit)
