# Duplex Print Offset Correction Tool

A single-file, browser-based tool that fixes page misalignment in duplex (double-sided) printed PDFs by shifting even-numbered pages by a user-defined X/Y offset.

---

## The Problem

When printing double-sided documents, printers often have a slight mechanical misalignment between the front and back of the page. This shows up as content on even-numbered pages being shifted up, down, left, or right compared to odd-numbered pages — making headers, footers, margins, or punched-hole areas look inconsistent when held up to the light or bound.

## What This Tool Does

It takes your PDF and shifts the **content of every even-numbered page** (pages 2, 4, 6, …) by a precise amount you specify in millimetres — horizontally (X) and/or vertically (Y). The corrected file is then downloaded back to you, ready to print.

Everything runs **entirely in your browser** using [pdf-lib](https://pdf-lib.js.org/). Your PDF is never uploaded to any server.

---

## Usage

1. Open `duplex_fix.html` in any modern browser (Chrome, Firefox, Edge, Safari).
2. Drop your PDF onto the drop zone, or click **browse** to select it.
3. Enter your offset values:

   | Field | What it does |
   |---|---|
   | **Vertical (Y)** | Shifts even pages up (`−`) or down (`+`) |
   | **Horizontal (X)** | Shifts even pages left (`−`) or right (`+`) |

4. Click **Correct & Download**.
5. The corrected file saves as `<original-name>_corrected.pdf`.

### Finding the right offset

Print a test page duplex, hold it up to the light, and measure how far off the back side is from the front. Enter that distance (in mm) as your offset. Start small — typical printer misalignment is 1–5 mm.

---

## Technical Details

- **Runtime:** Pure browser — no server, no backend, no install.
- **PDF engine:** [pdf-lib](https://pdf-lib.js.org/) loaded via CDN (`unpkg`).
- **Coordinate system:** PDF coordinates have Y increasing upward, so a positive Y input ("down") is internally negated before being passed to `translateContent()`.
- **Affected pages:** Even pages by PDF page index (index 1, 3, 5, … = printed pages 2, 4, 6, …).
- **File format:** Input and output are standard PDF. No metadata is stripped.

---

## Requirements

- A modern browser with JavaScript enabled.
- An internet connection on first load (to fetch pdf-lib from the CDN). After that it can be used offline if the browser has cached the script, or you can self-host pdf-lib locally.

---

## File Structure

```
duplex_fix.html   — the entire tool, self-contained in one file
```
