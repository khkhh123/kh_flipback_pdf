# Flipback

English | [한국어](README.ko.md)

A PDF viewer you flip through like a printed paper. **Let go, and you are back on the page you were reading.**

![Holding Space to riffle through pages, then returning to the page being read](docs/skim_en.gif)

**[Try it now](https://khkhh123.github.io/kh_flipback_pdf/)** · **[With notes beside it](https://khkhh123.github.io/first-author-note/)** · Need a PDF to test with? [Sample paper](docs/sample-paper.pdf)

> **Best used with notes.** Take notes as you read and tie them to the place in the paper: **[First Author](https://github.com/khkhh123/kh_notebook)**

> **Made for a computer.** The layout is designed for a wide 16:9 monitor (1920×1080 or larger). A phone screen is too narrow to use it properly, so watch the demo above and open it on a computer.

Nothing to install and no sign-up. Your PDF is not uploaded to a server; it opens in your own browser.

## Why it exists

Reading a paper on a monitor, you scroll down to glance at a figure or an equation and then have to find your way back up. With a printed paper you keep a finger in the page, riffle ahead and drop straight back. Flipback puts that motion on the screen.

## How it differs from a usual PDF viewer

| | Usual PDF viewer | Flipback |
|---|---|---|
| A quick look ahead | Scroll, or jump by page number | Hold `Space` and move the mouse sideways |
| Getting back | Press Back, or find the place again | Let go |
| Pages you keep returning to | Pick from a bookmark list | Finger bookmarks: `F` to set, hold `1`–`9` to look |
| Notes on a page | Seen only when that page is open | They stick out from behind the page, always in view |

## Try it

- **Viewer only:** https://khkhh123.github.io/kh_flipback_pdf/
- **With notes beside it:** https://khkhh123.github.io/first-author-note/ (the notebook [kh_notebook](https://github.com/khkhh123/kh_notebook) on the left; words in a note can link to a sentence or figure in the paper)

Drop a PDF on the page, hold `Space` and move the mouse sideways. Everything else is below.

---

## Details

### Features

- Runs in the browser. PDFs, notes and your place stay in your own browser, unless you turn on saving to your own Google Drive.
- One page, two pages, fit width, zoom, finger bookmarks (`F`, then hold `1`–`9`).
- Zoomed in, hold Space and move up or down to look elsewhere on the page. Your zoom is kept; add Shift to see the whole page.
- Sticky notes: drag the note pad onto the bottom strip and it stays tucked behind that page with its text showing, or drop it on the paper. Click a note to write, drag it to move it. Notes stay in your browser only and are not written into the PDF. Use the copy button to take them out.
- Korean and English.

### Saving to your Google Drive (optional)

`Save to Drive` keeps the PDFs you open and their notes in the folder you choose in your own Google Drive, and `My papers` continues them on another computer. Only people who press the button sign in, and only files made by this app (`drive.file`) are accessed. A sign-in lasts about an hour; after that, press `Resume Drive`.

On your own site, enable the Google Drive API in Google Cloud Console, create an OAuth client ID (web application) and put it in `GOOGLE.clientId` in `index.html`. While it is empty the button stays hidden. The API key below is not needed for this.

### Opening PDFs already in Drive (optional)

The "Open from Drive" button is hidden until you set it up. Visitors are asked for access only when they press it.

1. In Google Cloud Console, create a project and enable **Google Picker API** and **Google Drive API**.
2. Set up the OAuth consent screen with the scope `drive.file` (only files the visitor picks).
3. Create an OAuth client ID (Web application) with your site as an authorized JavaScript origin, e.g. `https://USER.github.io`.
4. Create an API key, restricted to your site and the Picker API.
5. Fill in `GOOGLE` near the top of the script in `index.html`. `appId` is the project number. These values are visible to visitors by design, so the restrictions in steps 3 and 4 matter. Never put a client secret here.

### Third party

[PDF.js](https://github.com/mozilla/pdf.js) 3.11.174 (Apache License 2.0), loaded from cdnjs. `cmaps.json` repackages the character maps shipped with PDF.js (from Adobe, BSD license; see `CMAPS-LICENSE`).

## Privacy

[Privacy policy](https://khkhh123.github.io/kh_notebook/privacy.html) · Feature use is counted anonymously and can be turned off in the app.

## License

All rights reserved. Free to use for your own work; copying, modifying or redistributing the code needs permission. See [LICENSE](LICENSE) and [third-party notices](THIRD-PARTY-NOTICES.md).
