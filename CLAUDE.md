# 108 ToolBox — context for Claude

Read this first. It is loaded automatically in every session opened in this
folder, so you never need to be told the project's history again.

**What this is:** a static site of free browser-based utilities, live at
<https://108toolbox.in>. Plain HTML, CSS and JavaScript. No framework, no npm,
no build step, and it stays that way.

**Where it stands:** 108 of a planned 108 tools are built, tested and live
(2 Oct 2026), and the AdSense code is on the tool pages (rule 7), waiting
for Google to approve the site. Work now is fixing what testing finds.

---

## The rules that matter

### 1. A new tool is four steps, and nothing else changes

1. Copy `tools/_template.html` → `tools/<slug>.html`, work through every `TODO`
2. Add one object to `js/tools-data.js` — **the registry, the spine of the site**
   — in its **A–Z place by the name on the card**, not at the bottom
3. Add one `<url>` to `sitemap.xml`
4. Run `python check.py`

The array is read top to bottom, so it is kept in one order: A–Z by `name`,
lowercased. `main.js` sorts the same way before it paints, so a tool dropped
at the bottom still shows up in the right place — but then the file would be
the only thing on the site telling a different story. `check.py` check 2c
fails on an out-of-order array and names the tool it belongs after.

`main.js`, `style.css` and the navbar are written to work untouched at 108
tools. **If you find yourself editing `main.js` to add a tool, stop** — you
have gone off the path. (Editing it for a site-wide design change is fine.)

### 2. Never type a tool count into a page

`108 tools live` is not typed anywhere. Any element with `data-tool-count` is
filled in by `main.js` straight from the registry:

```html
<span data-tool-count="live">108</span> tools live
<span data-tool-count="remaining">47</span> on the way
```

This used to be hand-typed in `index.html`, `tools.html` and `about.html`, and
it went stale on the live site **twice** — the page said "15 tools live" while
the grid underneath it showed 20. The number left in the HTML is only a
fallback for the moment before JavaScript runs.

**That fallback is now checked.** Calling it "only a fallback" is exactly why
nobody noticed it rotting: it sat at 25 while the registry held 45, so every
visitor with JavaScript off and every crawler that does not render read the
wrong number on three pages. `check.py` now fails if any `data-tool-count`
span disagrees with the registry, and tells you the number it should be. It
also fails if the spans disappear entirely, which would mean the markup was
renamed and `main.js` had quietly stopped filling anything in.

**And the same number in `ROADMAP.md`.** The **Built** column and the tick
beside each slug rotted exactly the same way — the column read 45 while 51
tools were live, so the one document that says what is left to do was
overstating the work remaining. `check.py` 4g derives both from the registry.
A tick that is wrong in either direction fails: one hides finished work, the
other sends you to build something twice.

### 3. Bump `?v=` whenever you touch `css/` or `js/`

Every page links its assets like this:

```html
<link rel="stylesheet" href="css/style.css?v=2">
```

GitHub Pages sends `Cache-Control: max-age=600`. Without a new version stamp a
returning visitor keeps the old stylesheet and swears nothing changed.
Find-and-replace `?v=46` → `?v=47` across all 118 pages (currently `?v=46`,
573 occurrences: 572 in tags and the worker address inside
`regex-tester`'s script), the template included.

**This is checked now — it failed three times on memory alone.** The worst was
the quietest: tools 46 and 47 were added to `js/tools-data.js` without a bump,
so every page still asked for `tools-data.js?v=9`, the exact URL browsers
already held with 45 tools in it. Both pages returned 200, the server served
the new registry, `curl` reported 47 — and the site still looked untouched to
anyone who had visited before, because their browser never asked. `curl` has
no cache, which is exactly why verifying with it proved nothing.

`assets.lock` holds the current stamp and a hash of every file in `css/` and
`js/`. `check.py` fails if those files move and the stamp does not, and names
the number to bump to. It also fails if pages disagree about the stamp, which
is a half-finished find-and-replace and hands some visitors the new CSS with
the old script. When you bump correctly, the lock updates itself — commit it
with the change. The hash normalises line endings first, because Git rewrites
LF to CRLF on checkout here and raw bytes would disagree between machines.

### 4. Three scripts, and you run all three before a deploy

```
python check.py        reads the files   — markup, titles, meta, canonicals,
                                           JSON-LD, the registry, links
python test_tools.py   RUNS the files    — every tool, in real Chrome,
                                           driving the real controls
python security.py     ATTACKS the files — hostile text in every box, hostile
                                           files in every file input, every
                                           button pressed, every page checked
                                           for a script error or a CSP block
```

`check.py` never executes a line of JavaScript. A tool that throws on the
first keystroke still has a perfect title, a valid canonical and clean
JSON-LD, and `check.py` will wave it through.

**`test_tools.py` runs all 108, not just the one you changed.** That is the
point of it — a shared change like a `main.js` edit or a `?v=` bump can break
a tool you never opened. It also **fails if a registered tool has no test at
all**, so a new tool is not finished until its assertions exist. One tool
while you work: `python test_tools.py gst-calculator`.

**Tests that wait on the browser race a virtual clock.** Headless Chrome runs
on a clock that jumps to the next timer whenever the page looks idle, and
reading a blob or decoding an image is real work on another thread that looks
idle to the page. Without care the clock leaps to the test's time limit while
the read is a millisecond from done, and the test is declared stuck:
`image-splitter` failed about half the time this way. Every test body now runs
with a 1 ms heartbeat timer (see `HARNESS`), so the clock moves in small steps
and that work gets real time. Use `waitFor` for such waits, and give a slow
tool its own entry in `BUDGET_MS`.

**A tool that produces a standard artefact (a barcode, a QR code) is judged by
a decoder that is not its own.** `barcode-generator` and `qr-code-generator`
were each checked by decoding their real output with OpenCV and with a
separately written decoder, and the test suite locks the verified results in.
`js-minifier` is judged by acorn, which Node ships behind `--expose-internals`
(`node --expose-internals`, then `require("internal/deps/acorn/acorn/dist/acorn")`):
the syntax tree after minifying must equal the tree before, on the site's own
scripts and on thousands of variants with random line breaks and semicolons
stripped. A test that only ever passes has not shown it can fail: plant bugs and
see. The mutation runs for these three tools each found something a plain run
missed, including two real bugs in `js-minifier` after every case had passed.

`markdown-previewer` is judged the same way, by two other implementations of the
standard: 630 hand-written documents and 21 task lists compared with markdown-it
and marked before anything was locked, then 150,000 random documents with every
difference adjudicated. Its preview is built from the converter's token stream
with `createElement` and `textContent`, never by parsing a string of HTML, so a
typed `<script>` has nowhere to go; `test_tools.py` audits every element and
attribute in the preview after 30 hostile documents. Two real bugs came out of
writing and running its test: a space between `*a* **b**` in a list item was
thrown away as "structural" whitespace, and the message "1 image is not loaded"
was shown about pictures that were in fact displayed.

**PDF tools are written by hand and judged by Windows' own PDF engine.** No
PDF library is installed or shipped. `image-to-pdf` writes the file itself
(header, numbered objects, a byte-exact xref table) and was checked by
opening every PDF it made with `Windows.Data.Pdf` from PowerShell, which
shares no code with this site: page count, page size and a rendering of every
page, compared with the page worked out independently in Pillow (64 pages in
ten PDFs, all eight EXIF turns, transparency, A4 and Letter, margins, a 1-pixel
picture and one wider than any reader accepts). Inside `test_tools.py` the
browser is the referee for EXIF: the PDF's own drawing matrix is replayed on a
canvas and compared pixel for pixel with the file as the browser shows it.

`merge-pdf` and `split-pdf` share a hand-written reader and page copier
(about 1,200 lines: lexer, cross-reference tables and streams, the hybrid
layout, object streams, row predictors, a Flate unpacker of its own, and a
repair pass that finds the objects of a damaged file by scanning it). It was
judged the same way: the reader opens real files from Chrome and Pillow plus
eight layouts written from them (object streams, raw and predicted
cross-reference streams, hybrid, CR LF, ASCIIHex over Flate, an incremental
update, a type-less /W) and three damaged ones; Windows certified every valid
layout, and every page the copier produced from any of them renders
identical to its source. The unpacker matches Node's zlib on 3,920 streams;
3,000 randomly damaged PDFs never crashed or hung the reader. Writing the
layouts found a real bug: a hybrid file was read as damaged, because the
table's "free" entries were allowed to hide the /XRefStm ones.

`pdf-metadata-editor` writes the whole document again (`gatherDocument` in
the core walks it from the catalog down), because an ordinary edit leaves the
old details in the file. Its referee is a second PDF reader written in Python
(`pyreader.py`, shares nothing with the JavaScript one): what the page shows
in each box must equal what Python decodes from the source (UTF-16,
PDFDocEncoding, UTF-8 with its mark), the saved details must equal the edits
worked out in Python, every removed value must be absent from the saved
bytes in every encoding, and Windows must render every page as before. It
warns when a PDF is digitally signed: rewriting breaks the signature.

`protect-pdf` encrypts with AES-256 (PDF 2.0, revision 6) through Web Crypto.
**Windows' PDF engine cannot open AES-256 files at all** (HRESULT 0x80048040
whatever the password; an RC4 file written in Python opens fine and a wrong
password gets "incorrect"), so it is not the referee here. The referees are:
Chrome's own PDF viewer (PDFium), driven over the DevTools protocol with
Node's built-in WebSocket, typing the password and comparing screenshots
with the source's; a decryptor in Python whose AES is Windows' CNG through
ctypes (checked against FIPS-197's known answers), which decrypts every
string and stream so Windows can render the result page by page; and, in
the browser test, known answers: the page's randomness is replaced by a
fixed byte sequence and /U /UE /O /OE /Perms must equal values computed in
Python. The sequence was picked so one of the slow hashes ends one round
past its edge; with random salts a "stops a round early" bug was caught
only one run in eight or so. Passwords are printable ASCII only: readers
turn other characters into bytes differently (SASLprep), and a file that
opens in one reader and not another is worse than a refused character.

`compress-pdf` writes the packed layout of PDF 1.5 (small objects in object
streams, a cross-reference stream), packs streams with the browser's own
`CompressionStream`, and saves colour pictures again as JPEG through a
canvas. Without the object streams, rewriting a PDF from Chrome made it
*bigger*. Only 8-bit RGB pictures (DeviceRGB, or an ICC profile with N 3)
are touched: a canvas can only write colour JPEG, and the grey JPEGs in
Chrome's PDFs are often the soft edges of shadows, so grey, CMYK, indexed,
16-bit, masks, colour-key /Mask and /Decode pictures keep every byte. A
JPEG's EXIF block is cut out before the browser decodes it, or the browser
would turn the picture that the PDF's own drawing already places. A
picture, a stream and the whole file are each replaced only when smaller.
Judged by Windows on ten PDFs at all three levels: lossless pages render
identical (0.000), lossy ones within 1.5, text-only pages 0.000.

`pdf-to-image` is the one PDF tool that does not use the hand-written code:
drawing a page needs fonts, shadings, JPEG 2000 and the rest of the PDF
imaging model, which is a renderer, not a reader. It runs **pdf.js 6.3.289**
(Apache 2.0), kept in `js/lib/pdfjs/` with its LICENSE and a README giving the
source and npm's integrity hash; nothing comes from anywhere else. It is
loaded the first time a PDF is chosen, never before. Before touching it:

- Its worker resolves relative addresses from its own folder, so every
  address given to `getDocument` is absolute (`new URL(LIB, location.href)`).
  A relative `wasmUrl` once became `js/lib/js/lib/pdfjs/wasm/`.
- Over http(s) the **worker** fetches the character maps, fonts, wasm and
  ICC files, and a worker is not bound by the page's `<meta>` CSP. Opened
  from `file://`, pdf.js fetches them from the page instead, where
  `connect-src 'none'` refuses them - Japanese text silently vanished. So
  `test_tools.py` serves the slugs in `HTTP_SLUGS` from Python's own server
  on 127.0.0.1, and fails the test if anything asked that server for a file
  that is not there: a wrong standard-font address shows on the page only as
  a fallback glyph, but always as a 404.
- `PDFDocumentProxy.destroy()` is gone in 6.x. A document is closed with
  `doc.loadingTask.destroy()`, and a refused loading task is destroyed too,
  or every wrong password leaves a worker running. The test counts workers
  started and closed.
- The worker's work does not hold the virtual clock. The test body runs a
  "pacer" interval that spends real time on every tick; without it an
  AES-256 password check (a fifth of a real second) timed out at 60
  virtual seconds.

Judged against Windows.Data.Pdf drawing the same pages at the same pixel
size: 16 PDFs (Chrome-printed pages, turned, cropped and empty pages, RC4
and AES-256 with their passwords, JPEG 2000, fonts missing from the file;
72, 150 and 300 DPI; PNG and JPG) agree within a mean difference of 1.1,
where two different pages differ by 7.4 or more. Two differences are known
and are not pdf.js's: Windows draws text filled with a clipped gradient (the
home page's heading) as a solid bar, and a font missing from the file is
drawn in each renderer's own substitute, so those pages are compared by
layout instead.

**Headless Chrome's clock is virtual, so a long wait needs a big budget.**
Reading 201 pictures took six real seconds and several hundred virtual ones;
the 1 ms heartbeat makes the virtual clock run far ahead of the real one
while the browser decodes. `image-to-pdf` has a `BUDGET_MS` of 500000 for
that reason, not because it is slow. The same clock means a test must never
time a race with timers ("the first read ends 200 ms in, check at 250"): a
real read finishes at an unknown virtual time. `pdf-metadata-editor`'s test
holds each read until the test lets it through instead.

**The heartbeat now spends real time on every tick (2 Oct 2026).** Even with
it, the clock ran about a hundred times faster than work on other threads,
and under load `compress-pdf` failed about one run in three: a 120-second
wait ran out while a photo was still being encoded, and every step after it
fell out of line. The harness's heartbeat now spins briefly on each 1 ms
tick, which keeps the clock near real time for every test at once (the full
run went from about 3 minutes to about 6). `pdf-to-image` and
`compress-pdf` run a stronger pacer of their own. A timeout in a heavy test
is a test problem to fix, never a re-run until it passes.

**`regex-tester` matches on a thread of its own** (`js/regex-worker.js`).
A pattern such as `(a+)+$` on text that nearly matches runs effectively
forever, and a regular expression cannot be interrupted, so on the page it
froze the tab for half a minute. The worker is ended after 3 seconds and a
fresh one started; a page opened from a file (no workers there) matches on
the page as before, which is the path `security.py` exercises. Its test runs
over http (`HTTP_SLUGS`) and waits on `#highlight`'s `data-state`. The
worker's address carries the `?v=` stamp, and `check.py` counts it.

**A Chrome that runs out of time is ended as a whole tree.** `run_chrome()`
in `test_tools.py` and `security.py` uses `taskkill /T`: killing `chrome.exe`
alone left a renderer stuck in a page's endless loop holding the output pipe,
and the run waited for twenty minutes until it was stopped by hand.

**The harness and the security probe go in front of the LAST `</body>`.** A page
that builds an HTML document in its script has `"</body>"` inside a string, and
`str.replace` put the harness in the middle of that string: the page then
threw a syntax error and the test reported "produced no result at all", which
looks exactly like a page that never loaded. Both `test_tools.py` and
`security.py` use `rpartition` now.

`security.py` exists because neither of the others asks what happens when the
text is hostile. `json-formatter` printed the browser's own `JSON.parse` error
into an `innerHTML` message box, and V8 quotes a piece of the input back inside
that error — so pasting `<iframe onload=zq>`, eighteen characters, put a live
iframe on the page and ran its handler. Both other scripts were green. A
machine typing an attack into every box found it in one pass, and found it on
exactly one page out of sixty-seven.

**Files are attacked too, and a file's NAME counts as text.** Every tool with a
file input is given a real picture named `<iframe onload=zq>.png`, has every
button pressed, and is then given a corrupt PNG and a truncated JPEG. The name
must never become an element and the corrupt files must never make the page
throw. This was added when `image-metadata-viewer` started parsing bytes
somebody else wrote, and it was negative-tested: changing one `title =` to
`innerHTML =` in `image-splitter` fails with `HANDLER_RAN=YES` on that page and
no other. If a tool shows a file's name anywhere, it goes in with
`textContent` or an attribute, never `innerHTML` (rule 11).

**Every page is opened as a phone, too (part 5).** On 2 Oct 2026, 16 tool
pages scrolled sideways on a 375px phone (25 at 320px) and no check had
noticed: `.workspace` and `.stats` used bare `1fr` columns, and a bare `fr`
column can never be narrower than its widest content — the longest option
of a `<select>`, a big rupee figure — so the panel pushed the page wider
than the screen. The columns are `minmax(0, 1fr)` now, three stat tiles
stack below 520px and their figures scale with the screen. Part 5 opens
every page with Chrome's own device emulation at 320px and 375px (over the
DevTools protocol, from Node, because a headless window will not go below
about 485px, where it caught only six of the sixteen) and fails any page
wider than the screen. It was negative-tested against the old CSS. **Never
write a bare `1fr` in a grid that holds form controls or figures.**

It needs Chrome and Node, and takes about twelve minutes. `check.py` and `test_tools.py` run
every time; `security.py` runs before a deploy that touched any tool's own
code, and always when a tool is added.

Adding a tool means adding its test body to `T` in `test_tools.py`. All three
green, then push.

### 5. Never type a `\uXXXX` escape into a tool's `<script>`

It can land in the file as the literal character. U+2028 and U+2029 are
JavaScript line terminators, so a regex literal containing one does not parse —
the file looks perfect in an editor and the entire tool silently does nothing.
Build the pattern from code points instead; `tools/whitespace-remover.html`
shows the pattern.

### 6. Nothing is ever uploaded

Every tool runs client-side — canvas, Web Crypto, the hand-written PDF code,
and pdf.js served from this site for `pdf-to-image`. `currency-converter`'s
rates are a file on this site (`data/rates.js`, kept fresh by a GitHub
Action, see Deployment), so even that tool's visitors fetch nothing from
anywhere else. The homepage
promises "nothing is uploaded, nothing is stored" and that promise must stay
literally true. It is the site's only real differentiator. See the
"Tools to never build" section of `ROADMAP.md` before adding anything that
touches a server, a third-party API, or someone else's content.

### 7. Do not add Google Analytics

The site has no analytics, and `privacy.html` section 8 says so. If
analytics are ever wanted, use Plausible, Umami or Cloudflare Web Analytics,
and change section 8 first.

**Advertising: the promises were rewritten first, as decided.** The owner
wanted ads once all 108 tools were live, and not before. On 2 Oct 2026, with
108 live and **before any ad code**, every "no ads" / "no tracking" promise
was rewritten in its own commit: the footer of all 118 pages ("No sign-up,
no file uploads."), the homepage hero ("nothing uploaded · no sign-up"),
`privacy.html` sections 6, 7, 8 and 10 (Google AdSense named, its cookies,
consent in the EEA/UK/Switzerland, the opt-out) and `disclaimer.html`
section 9. What stays true and must never be dropped: the tools never send
anyone's text or files anywhere. The checklist for the ad code itself is in
`ROADMAP.md` under "Advertising, once 108 is reached".

**The ad code (AdSense, publisher `ca-pub-2468238593433239`, one responsive
unit, slot `3961059137`).** Where it is, and why:

- **One unit per tool page, below the tool and its check-the-result notice**,
  never among the controls: an accidental click on a site of buttons is an
  AdSense violation. The loader script is in the `<head>`. The `.ad-slot`
  shows no label and takes no space until Google fills it (`tool.css`).
- **No ads on `protect-pdf`, `password-generator`, `jwt-decoder`,
  `hash-generator`**: people type passwords and keys there, and the ad
  script runs inside the page. None on the homepage, the tools list or the
  policy pages either.
- **Two policies.** A page without ads keeps the strict one
  (`connect-src 'none'`, nothing can leave). An ad page opens Google's ad
  servers and nothing else (`*.googlesyndication.com`, `*.doubleclick.net`,
  `*.google.com`, `*.gstatic.com`, `*.adtrafficquality.google`,
  `adservice.google.co.in`; images from any https), and its referrer
  policy is `strict-origin-when-cross-origin`. One real load of the ad
  script under that policy, on 2 Oct 2026, raised no violation.
- `check.py` 4k enforces all of it — the list of ad-free pages, the exact
  policies, one loader and one unit with the right ids, the unit between
  the notice and the text, and that `ads.txt` names the same publisher —
  and was negative-tested with twelve planted mistakes. The template
  carries the ad code, so a new tool gets it; `build_tool.py` takes it out
  again for a page on the ad-free list.

**Never let a test load a real advertisement.** The test runs open pages
hundreds of times a day; ad requests from them are invalid traffic, which
AdSense punishes up to closing the account. Every Chrome that
`test_tools.py` and `security.py` start is given `NO_ADS_FLAG`, which makes
Google's ad hosts fail to resolve: the request dies at once and the page
carries on with an empty slot. Any new script that opens pages in a browser
must do the same, and nobody connected with the site ever clicks its ads.

### 8. Never name another website on the site

Not a comparison, not a "better than X", not a link, **not one letter**. The
owner's instruction, and it is the right call: naming a competitor on your own
pages sends visitors to look them up, hands them a free mention, and dates the
page the moment they change. Keep every page about what this site does.

Competitor research belongs in `ROADMAP.md`, which is a working document, not
a page anybody lands on. The 123apps note under **PDF** is the shape to
follow.

This is about *other websites*, not about honest disclosure. `privacy.html`
naming GitHub Pages as the host stays — it is a legal requirement and it is a
supplier, not a rival. Same for a library credited in a code comment.

### 9. Mark where every block starts and ends — in every file

The owner asked for this so a bug can be found and fixed without reading the
whole file, and on 3 Oct 2026 asked again, wider: **every function, feature,
tab and tool, in the HTML too, down to a row of buttons.** Reading the marker
names down a file tells you which block to open. That only works if it is
true of **every** block — one unmarked block and you are back to reading the
whole file.

The same pair in each language:

```js
/* ---- START: recovering the base from a GST-inclusive total ---- */
function removeGst(total, rate) {
  return total / (1 + rate / 100);
}
/* ---- END: recovering the base from a GST-inclusive total ---- */
```

```html
<!-- ---- START: the "Amount in rupees" box ---- -->
<div class="field">
  <label for="amount">Amount in rupees</label>
  <input type="number" id="amount" value="1000">
</div>
<!-- ---- END: the "Amount in rupees" box ---- -->
```

```css
/* ---- START: 8. the buttons ---- */  …rules…  /* ---- END: 8. the buttons ---- */
```

```python
# ---- START: 4k. Advertising: where it is, and where it must never be ----
# ---- END: 4k. Advertising: where it is, and where it must never be ----
```

Name the **job**, not the function — "recovering the base from a
GST-inclusive total" is findable six months later; "removeGst helper" is not.
In the HTML, name a block by **what the visitor sees** — its label in quotes
(`the "GST rate" choice`, `the buttons: Copy, Download, Clear`,
`the figures: Base amount, GST, Invoice total`) — so the words on the screen
find the code. An END may repeat its START's label or shorten it. Pairs nest
(a panel's pair holds its fields' pairs); they never cross. A START may carry
an explanation on the lines after it, inside the same comment.

**What must be inside a pair** (`check.py` 4h, with 4i for crossing):

- **JavaScript** — every top-level statement of each tool's own script and of
  `js/*.js`: the element lookups at the top, every function, the wiring at the
  bottom, the first run. The lines that only open or close a page's
  `(function () { ... })();` wrapper are exempt.
- **CSS** — every rule in `css/*.css`. Sections are numbered pairs; a part
  inside a section with its own heading gets a nested pair.
- **Python** — every top-level statement of the scripts in this folder and
  `.github/` (imports and the opening docstring are exempt). Each tool's test
  body in `test_tools.py` has a pair of its own, `the test for <slug>`.
- **HTML** — every element in `<head>` and `<body>`; every block of the page
  content; every section of the text below a tool (one pair per `<h2>`); and
  in the tool, **every panel, and every block inside a panel in a pair of its
  own** — a field, a row of buttons, a row of figures, an output, a message
  line. A heading part-way down a panel shares its block's pair. A pair must
  open and close among the children of one element.

It was not true. When it was first measured, **4 of 56 pages complied and 197
functions sat outside any pair**; they were marked in six batches. On 3 Oct
2026 the rest followed: 3,585 pairs in the HTML of 118 pages, about 250 in
the JavaScript, 47 in the CSS and about 140 in the Python — each batch
checked to have changed no element, attribute, word, rule or statement (the
page's tree, the stylesheet's rules and Python's syntax tree compared before
and after). `check.py` was then given thirteen planted mistakes — a field
with no pair, two fields in one pair, crossed pairs, a START closed in
another element, unmarked wiring, a stylesheet section, a Python function, a
tool's test — and failed on every one.

Nested helpers are exempt — a function inside another function is already
inside its parent's block, and `timestamp-converter` legitimately declares
`fail()` twice in two scopes.

### 11. Anything going into `innerHTML` that the visitor wrote gets escaped

`textContent` is the default and always the right answer when the output is
plain. Use `innerHTML` only when the message genuinely carries markup — a
`<strong>` or a `<br>` — and then put every value that came from outside this
repository through `escapeHtml()` in `js/tool-helpers.js`.

"Came from outside" is wider than it looks. It is not only the textarea. It
is anything downstream of it, and the one that actually bit was the browser's
own error object:

```js
catch (error) {
  setMessage("Invalid JSON. " + error.message + ...);   // error.message
}                                                       // quotes the input back
```

Numbers you computed are safe. A word list you wrote is safe. A string that
passed through the visitor's keyboard, or through any library that echoes it,
is not — however well filtered it looks. `word-counter` was safe only because
a regex sixty lines away happened to strip every dangerous character; it is
escaped now anyway, because that is not a property anyone would think to
preserve while editing the regex.

`security.py` enforces this by attacking, not by reading, so a new tool is
covered the moment it exists.

### 10. Every tool page carries the check-the-result notice

The owner's instruction, and a correct one: **a tool can be wrong, and the
visitor has to be told so where they read the answer.** Not buried in the FAQ,
not only on `disclaimer.html` — directly under the tool.

```html
<!-- ---- END: the tool itself ---- -->
<!-- ---- START: the check-the-result notice ---- -->
<aside class="tool-warn">…Check the result before you rely on it…</aside>
```

It is in `tools/_template.html`, so a new tool inherits it by copying. Do not
reword it per tool — one sentence everywhere is what makes it read as a
standing policy rather than an admission about that one page. A tool with a
risk of its own adds a second, specific line inside its own output, the way
`sip-calculator.html` says returns are not guaranteed.

Both scripts enforce it, and they catch different failures:

- `check.py` fails if the markup, the wording or the `disclaimer.html` link
  is missing from any tool page.
- `test_tools.py` fails if the notice is in the markup but **not on the
  screen** — zero height, `display:none`, hidden, transparent. `check.py`
  cannot see that, because it never executes CSS. This was proved by hiding
  the notice on `word-counter.html`: `check.py` passed it, the browser run
  caught it.

`check.py` also compares the two dark-theme blocks token for token. They are
deliberate duplicates — the OS preference and the site's own toggle — so a
token added to one and forgotten in the other is always a bug, and it only
shows for half the visitors. `--warn` shipped exactly that way for ten
minutes: cream-on-cream, unreadable, for anyone using the toggle.

### 12. Guides: articles that go with a tool (added 22 Oct 2026)

AdSense refused the site ("Low value content") after a review was requested
on 12 Oct 2026, and the same message was still showing on 21 Oct (the owner
says a second review was sent and also came back), while Search Console showed
104 pages indexed. A site that is only tools reads
as thin, so the site now has a **Guides** section: `guides.html` (the list) and
`guides/<slug>.html` (one article each, 600-900 words, real worked numbers).

- **Every guide is tied to a tool.** It links to its tool in the article body
  (`../tools/<slug>.html`) and the tool's text links back to it.
- **Adding a guide is four steps:** copy an existing guide in `guides/` and
  replace the title, description, canonical, og tags, breadcrumb, `<h1>` and the
  `<section class="tool-info prose">` body; add its `<li>` to `guides.html`
  (newest first); add its `<url>` to `sitemap.xml`; add a link to it from the
  tool's own page; run `python check.py`.
- **`check.py` 4p** fails if a guide is not listed on `guides.html`, not in the
  sitemap, links to no tool in its body, or links to another website (rule 8).
  The markers (rule 9), SEO basics, ad-free policy and dead-link checks cover
  `guides/` too. Guides carry **no ad code** (strict policy) until AdSense
  approves the site; then decide.
- **Check every figure.** Work each number out by script, and say "as of" for
  anything that can change (GST slabs). No personal financial advice: state
  assumptions, say returns are not guaranteed, point to a registered adviser.
- The footer of every page has a "Guides" link. No CSS or JS was touched, so no
  `?v=` bump was needed.
- **Written (8, all planned ones, by 25 Nov 2026):**
  `guntha-cent-bigha-acre-explained` (area-converter),
  `how-to-calculate-gst-and-remove-it-from-a-bill` (gst-calculator),
  `sip-returns-explained-5000-a-month` (sip-calculator),
  `how-emi-works-formula-interest-split-and-savings` (emi-calculator),
  `ctc-to-in-hand-salary-where-the-money-goes` (salary-calculator),
  `numbers-in-words-lakh-crore-and-cheques` (number-to-words),
  `png-jpg-webp-which-image-format-to-use` (image-converter),
  `how-tools-work-without-uploading-your-files` (linked from privacy.html
  section 2). Each tool page named here links back to its guide.
- **Added the same day (2):** `simple-vs-compound-interest-how-an-fd-grows`
  (compound- and simple-interest-calculator) and
  `new-vs-old-tax-regime-fy-2026-27` (income-tax-calculator; its figures were
  checked against the live calculator in the browser, and it must be re-checked
  after every Union Budget, together with the calculator). BMI was skipped on
  purpose: the BMI page already explains the Asian-Indian cut-offs, so a guide
  would only repeat it, and the same goes for PDF compression (compress-pdf's
  own text already covers the levels and what is left alone). Write a guide
  only where it adds something the tool page does not say.
- **Every guide ends with "More guides"** (added 27 Nov 2026): two or three
  related guides by their own `<h1>` titles, then a link to every guide, in
  a pair named `the "More guides" section`, so a reader who finishes one has
  an obvious next page. A new guide gets this section too, and is added to
  the "More guides" of two or three existing guides on the same subject.
- **Every guide carries one `Article` block of structured data** (in the
  `<head>`, pair `the structured data Google reads`), made from the page:
  headline = the `<h1>`, description = the meta description, url and
  mainEntityOfPage = the canonical, datePublished = the day it was first
  committed, dateModified = the "Updated <date>" line in the introduction,
  author and publisher = the organisation 108 ToolBox. **When you revise a
  guide, change the "Updated" line and dateModified together**; check.py 4p
  fails if they differ, if the headline or url drift from the page, or if
  there is not exactly one block (four planted mistakes, all caught).
- **The homepage has a "Guides" section** (below Popular tools): three guides
  as plain links in the card style, plus "See all guides". Change which three
  by hand; the dead-link check covers them.

---

## Layout

```
index.html         Homepage — hero, search, popular grid
tools.html         All tools — search + category chips + grid (plus a plain
                   A-Z list of every tool, kept equal to the registry by check 4o)
guides.html        All guides - the front page of the Guides section
guides/*.html      One article per guide (rule 12)
about / privacy / contact / 404.html
css/style.css      Design system: TOKENS first, then components
css/tool.css       Tool pages only: panels, stat tiles, drop zones, tables
js/tools-data.js   THE REGISTRY — one object per tool
js/main.js         Renders grids, search, chips, theme, related strip
js/tool-helpers.js copyText, downloadText, downloadBlob, showToast,
                   formatBytes, formatNumber, formatRupees
js/lib/pdfjs/      pdf.js 6.3.289, as published; only pdf-to-image loads it
data/rates.js      Exchange rates, written by the bot below; never by hand
.github/           workflows/rates.yml + rates/update_rates.py: the rates bot
tools/*.html       One self-contained file per tool
tools/_template.html   Start here for a new tool (check.py skips `_` files)
check.py           Reads the files — run before every push
test_tools.py      RUNS every tool in real Chrome — run before every push
setup.py           One-time domain/name/email rewrite (already run)
```

**Docs:** `ROADMAP.md` (all 108 tools, phases, what never to build,
performance at scale) · `SEO.md` (traffic and keyword playbook) ·
`DEPLOY.md` (hosting and DNS) · `README.md` (quick start).

---

## Design system

Everything reads from tokens at the top of `css/style.css`. **Never hard-code a
colour or a size** — add a token first.

- Indigo `--primary` with a cyan `--accent` that only ever appears in gradients
- Dark mode is a deep blue-black (`#0b0d16`), not neutral grey
- Four category accents — Text violet, Image rose, Calculator amber,
  Developer emerald — driven by `data-cat` on the card, set in `main.js`
- Spacing is a strict 4px scale, `--s1` … `--s9`
- No webfonts, no image files. Icons are emoji, the favicon is inline SVG.
  The homepage weighs about 46 KB and should stay under 100 KB.
- **Every box, choice and tick box has a name a screen reader can read**: a
  `<label for>`, a `<label>` around it, or an `aria-label` for a box that
  sits inside a sentence ("What is [ ] % of [ ]?"). 40 boxes were announced
  as nothing but "spin button" until 3 Oct 2026; `check.py` 4l fails one now.
- **The homepage may be loud. A tool page must be calm** — someone landed
  there to do one job. Tool above the fold, always; explanation below it.

---

## Deployment

```
Host    GitHub Pages, branch main, folder /
Repo    https://github.com/RAVITEJAanand/108toolbox  (public)
Domain  108toolbox.in — GoDaddy DNS, 4 A records to GitHub + www CNAME
```

Push to `main` and it deploys in under a minute. Before pushing: run
`check.py`, and open the changed pages in a browser.

**Only the site is published.** Pages builds with Jekyll and `_config.yml`
leaves out the working files (`*.md`, `*.py`, `assets.lock`); Jekyll also
drops anything starting with `_` or `.`, which is why `tools/_template.html`
is not on the domain. Until 4 Oct 2026 a `.nojekyll` file published the whole
repository, ROADMAP.md included. A new working file in the top folder goes
into the exclude list (`check.py` 4n fails until it does), and a site file
must never start with `---` or have a name starting with `_` or `.`.

**Pull before you push: a bot commits too.** `.github/workflows/rates.yml`
runs on working days (15:40 and 19:40 UTC, after the European Central Bank
publishes its reference rates around 16:00 CET), runs
`.github/rates/update_rates.py`, and commits `data/rates.js` when the rates
are new, then asks GitHub for a Pages build. So `main` on GitHub moves
without you; `git pull --rebase` first, and the only file it ever touches
is `data/rates.js`. The updater refuses a feed that does not look like the
reference rates (codes, numbers, dates, at least 20 currencies, no rate
halving or doubling overnight) and leaves yesterday's file in place;
`check.py` check 4j refuses a `data/rates.js` that is anything but one
comment and one assignment of JSON, because the page loads it as a script.
GitHub switches off a schedule in a public repository after 60 days without
activity; the bot's own commits count, but if the page's "these rates are
N days old" warning ever shows on the live site, look at the workflow's runs
first. Local Python on this machine cannot verify the ECB's certificate (no
CA bundle); to run the updater here, fetch the XML with `curl` and pass the
file: `python .github/rates/update_rates.py ecb.xml`.

**HTTPS is live and enforced.** Resolved 19 Sep 2026. The certificate covers
`108toolbox.in` and `www.108toolbox.in`, and **Enforce HTTPS** is on, so
`http://` returns a 301 to `https://`.

A note for next time, because the diagnosis here was wrong twice.

The certificate was issued at **12:09 UTC** on 19 Sep 2026 with nothing done
to trigger it. For hours before that, the server answered with the generic
`CN=*.github.io`, which is indistinguishable from a failed request, and this
file said the request had stalled and that the custom domain had to be removed
and re-added.

The domain was in fact removed and re-added later that day, at 18:35 UTC -
the `Delete CNAME` and `Create CNAME` commits in the history. It made no
difference to the certificate: the one being served now still carries the
12:09 issue time, so no new certificate was ever requested.

**The lesson is to wait.** GitHub can take most of a day, and what the server
serves lags behind what GitHub has already issued.

Two ways to check, and they disagree during that waiting period:

```bash
# What the server is actually serving right now
echo | openssl s_client -servername 108toolbox.in -connect 108toolbox.in:443 2>/dev/null | openssl x509 -noout -subject

# What GitHub thinks, which turns green first
gh api repos/RAVITEJAanand/108toolbox/pages --jq '.https_certificate.state, .https_enforced'
```

`gh` keeps its login in the Windows keyring, and a terminal that cannot reach
the keyring reports "not logged in" when you are. Running `gh auth login` once
in that terminal fixes it.

**Google Search Console is set up.** Verified 20 Sep 2026 as a **Domain
property** (`sc-domain:108toolbox.in`), which covers the apex, `www`, `http`
and `https` in one go. Google added the verifying TXT record itself through
GoDaddy's official integration, so no DNS was edited by hand:

```
TXT  108toolbox.in  google-site-verification=odYOhro-hY_X3jyvTVuZRURPhaFkmY0zzpLcW6Upxtg
```

**Never delete that TXT record** - the property un-verifies the moment it goes.
The four A records and the `www` CNAME were untouched by the process; that was
checked afterwards, and the site stayed up throughout.

One trap, which cost a round trip here. A Domain property **rejects
`sitemap.xml`** in the Sitemaps box with "Invalid sitemap address". A Domain
property spans four protocol-and-host combinations, so it cannot guess which
one is meant. Give it the whole URL:

```
https://108toolbox.in/sitemap.xml
```

A URL-prefix property would have accepted the bare filename. The sitemap holds
one URL fewer than the site has pages (127 against 128 on 27 Nov 2026: 10 top
pages, 108 tools, 10 guides), and that is correct: `404.html` is deliberately
left out, because an error page must never be offered to an index.

"Discovered pages: 0" straight after submitting is normal - Google has only
accepted the sitemap, not yet read it.

**The homepage tells Google the site's name.** On 4 Oct 2026 a search for
"108 toolbox" on a phone opened `about.html`, not the homepage. The homepage
was correct (canonical to itself, no noindex, first in the sitemap), but it
carried no `WebSite` structured data, so nothing said which page *is* the
site, and About's heading "About 108 ToolBox" matched the words best. It now
has one `WebSite` block (name `108 ToolBox`, alternate names, url
`https://108toolbox.in/`) and `og:site_name`, as Google's site-names guide
asks; `check.py` 4m fails if the block goes, doubles, breaks, or stops
matching the title or the canonical (six planted mistakes, all caught).
Google still has to re-read the homepage: Search Console, URL Inspection on
`https://108toolbox.in/`, then Request indexing.

---

## What is built, and what is next

**Live (108):** add-line-numbers, add-subtract-days, add-pdf-page-numbers,
age-calculator, area-converter, average-calculator, barcode-generator,
base64-encoder-decoder, binary-decimal-hex-converter, bmi-calculator,
calorie-calculator, case-converter, character-frequency-counter, coin-flip,
color-code-converter, compound-interest-calculator, compress-pdf,
cooking-measurement-converter, cron-expression-parser, css-minifier,
csv-to-json, currency-converter, data-storage-converter,
date-difference-calculator, days-until-countdown, dice-roller,
discount-calculator, emi-calculator, favicon-generator, find-and-replace,
fraction-calculator, fuel-cost-calculator, gst-calculator,
html-encoder-decoder, html-minifier, image-color-picker, image-compressor,
image-cropper, image-converter, image-metadata-viewer, image-resizer,
image-rotator, image-splitter, image-to-base64, image-to-pdf,
income-tax-calculator, js-minifier, json-formatter, json-to-csv,
jwt-decoder, leap-year-checker, lorem-ipsum-generator,
margin-markup-calculator, markdown-previewer, meme-generator, merge-pdf,
text-to-morse, nato-phonetic-converter, number-to-words, password-generator,
pdf-metadata-editor, pdf-to-image, percentage-calculator, photo-watermark,
image-placeholder-generator, protect-pdf, qr-code-generator,
random-list-shuffler, random-number-generator, random-picker,
ratio-calculator, readability-score, regex-tester, remove-duplicate-lines,
remove-line-breaks, remove-pdf-pages, reverse-text, roman-numeral-converter,
rotate-pdf, salary-calculator, scientific-calculator, hash-generator,
shoe-size-converter, simple-interest-calculator, sip-calculator,
sort-text-lines, speed-converter, split-pdf, sql-formatter, stopwatch-timer,
svg-to-png, temperature-converter, text-diff-checker, text-repeater,
text-to-speech, time-zone-converter, tip-calculator, unit-converter,
unit-price-comparison, timestamp-converter, url-encoder-decoder,
slug-generator, username-generator, uuid-generator, week-number-calculator,
whitespace-remover, word-counter, working-days-calculator.

That count is checked: `check.py` fails if it drifts from the registry.
It read 30 while listing 40 for a whole batch, which is the same hand-typed
count problem rule 2 exists to stop, one file further out.

**All 108 are built.** Two need care every year, not just once:
`income-tax-calculator` after each Union Budget (see Maintenance in
`ROADMAP.md`), and `currency-converter`, whose rates bot must keep running
(see Deployment).

`salary-calculator` was built without income tax slabs on purpose: the
visitor types their own monthly TDS, so nothing in it goes stale. The slabs
live in `income-tax-calculator` alone, which is the one to update.

**Categories are 8 now**, expanded on 20 Sep 2026 at the 30-tool mark:
Text, Image, Calculator, Developer, Converter, PDF, Date & Time, Random.
Converter and Date & Time filled up on 21 Sep 2026 and their chips appeared
on their own, Random later, and PDF on 2 Oct 2026 with `image-to-pdf`. That is
the design working — **`main.js` draws a chip only
for a category that has at least one tool**, so `CATEGORIES` is the plan, not
the inventory. A chip that opens an empty grid reads as broken rather than
unfinished, which is exactly what the naive version of this change would have
shipped. `check.py` now also fails if a tool claims a category that is not in
the list; that typo used to be invisible, because the tool still rendered but
no chip ever matched it.

The footer "Categories" column lists only categories that have tools. Those
links are searches (`tools.html?q=pdf`), so adding an empty category there is
a dead link. Add each one when its category gets its first tool. All eight are
there now: PDF went in with its first tool, and Random, which had eight tools
and had simply been forgotten, went in at the same time.

**Rupees are grouped in lakhs and crores everywhere.** Every rupee amount
goes through `formatRupees()` in `js/tool-helpers.js`, which always uses
`en-IN` (12,34,567), whatever language the browser is set to; everything
that is not money keeps the visitor's own commas through `formatNumber()`.
Until 3 Oct 2026 only `income-tax-calculator` and `currency-converter` did
this, and a browser set to US English showed a ten-lakh SIP as 1,059,312.
The tests run in US English, so each rupee tool has a test that fails if
its amounts go back to the browser's grouping.

**A number too big to hold exactly is written as a power of ten.** Past
9,007,199,254,740,991 a JavaScript number loses digits, and toLocaleString
prints the ones it does not have: 10^20 acres came out as
4,356,000,000,000,000,600,000,000 square feet. `formatNumber()` and
`formatRupees()` write such a number as `4.356 × 10²⁴` (`formatBig()`), as
do the tools with formatters of their own (area, unit, speed, temperature,
cooking, average, percentage). Minus zero prints as 0 everywhere.

**The India angle is the real SEO edge.** `gst-calculator`, `sip-calculator`,
`salary-calculator`, `area-converter` and `number-to-words` (lakh/crore) have
high volume and weak competition, unlike "word counter". See `SEO.md`.

---

## Where things stand (last updated 27 Nov 2026)

**AdSense is not approved yet.** Site added, ownership verified, ad code is on
the tool pages, but the status is "Needs attention - Low value content".
A review was requested on 12 Oct and came back refused; the owner says a
second one was sent and refused with the same text too (seen 21 Oct). Google gives no more detail than three conditions: real quality
tools, ongoing curation, and genuine user interest.

What the data said (Search Console, domain property `sc-domain:108toolbox.in`):
indexed pages 27 (21 Sep) -> 65 (4 Oct) -> 104 (21 Oct); queries 91 -> 211; but
only 10 clicks and 2.4K impressions in three months, most impressions from one
query ("meme generator") the site ranks far down for. So the tools and their
text are fine (80% of each page is unique; checked), the site is new and
almost nobody visits it. Do **not** request another review in a hurry. All ten
guides were live by 25 Nov 2026; give Google two or three weeks to read them
and look for rising impressions and clicks before the owner asks again (aim:
mid-December 2026 or later), and say so rather than promising approval.

On 25 Nov 2026 (report dated 16 Nov): 112 indexed, 11 not indexed. Of those,
2 are http/www redirects and 1 is `index.html` pointing at `/` (both correct,
nothing to fix); 6 are "Crawled - currently not indexed" (the guntha guide,
week-number-calculator, json-to-csv, url-encoder-decoder, shoe-size-converter,
cooking-measurement-converter) and 2 "Discovered - currently not indexed"
(calorie-calculator, number-to-words). All 8 were checked: canonical right, no
noindex, in the sitemap, linked from tools.html, text not short (several are
among the longest) and the guide shares only 5% of its wording with
area-converter. Nothing on the site causes it; it is Google's choice for a
new site. The remedy is Request indexing, which the owner clicks (Claude's
click on it was refused by the safety check twice, in the built-in browser
and through the browser extension, so leave it to the owner). The owner
requested indexing for all 11 by 27 Nov 2026, plus guides.html and the new
guides. One inspection showed "Sitemaps: Temporary processing error"; the
live sitemap was valid (127 URLs, no duplicates), so that was Google's
side. Next look: Pages and Performance in mid-December.

**17 Dec 2026, the mid-December check.** Indexing is healthy: 120 indexed,
10 not (3 of them the harmless redirect/canonical rows), "Crawled - not
indexed" down from 9 to 3. No manual action, no security issue. But the
visibility has gone: impressions peaked on 30 Sep (849 in one day) and in
early October (Google trying a new site), faded through October, and have
been close to zero since 27 Oct; the last 28 days had 0 clicks and 47
impressions. The Links report shows **0 external links**: no other website
links to 108toolbox.in. That is the bottleneck now, not the code or the
content. A site nobody links to and nobody visits ranks nowhere, and AdSense
reads it as no user interest. Do not ask AdSense for a review in this state;
it would be refused a third time. What moves it is outside the repository:
real people sharing real tools where they are needed (owner's job), and
content in a language with less competition, such as Telugu (proposed to the
owner on 17 Dec 2026, not yet agreed).

What was done on 5-22 Oct 2026: `tools.html` got a plain A-Z list of every
tool (check 4o) because the grids are drawn by JavaScript and Google had
"Discovered - currently not indexed" on 49 pages with "no referring page";
`area-converter` got worked guntha/cent/bigha conversions; the Guides section
(rule 12) was built with 3 of 8 articles, and the other 5 followed on 25 Nov
2026 (with a fix to number-to-words: fifteen digits is just under ten crore
crore, not "ninety-nine thousand crore").

**Never do these for the owner:** click Request review, Request indexing,
anything in Google Ads (a separate account that spends money; leave it
alone), enter their
Google password, or click an advert. The owner (or their family) must also
never click the site's own ads. Reading Search Console in the built-in browser
is fine once the owner has signed in there themselves.

**On a new Windows computer** (what this project needs): Git, GitHub CLI and
Python 3.12 (`winget install Git.Git`, `GitHub.cli`, `Python.Python.3.12`),
then `gh auth login` (the owner does the login), then
`git clone https://github.com/RAVITEJAanand/108toolbox.git`, then
`git config user.name RAVITEJAanand` and `git config user.email <the owner's
email>`, then `python check.py`. `test_tools.py` and `security.py` also need
Chrome (`winget install Google.Chrome`, at its standard path; Edge will not
do) and Node (`winget install OpenJS.NodeJS.LTS`). Both were installed on the
owner's desktop on 26 Nov 2026 and the full suites run there: `test_tools.py`
108 tools, 5,501 assertions, 0 failed; `security.py` clean on every page.
`security.py` now opens the guides as well (they must load silently and fit a
phone like every other page). Their output is buffered, so a log file stays
empty until the run ends; run them in the background and wait.

Small traps met on the way: in PowerShell variable names are case-insensitive
(`$L` and `$l` are one variable); `git pull --rebase` needs `user.email` set or
it stops half way with the changes staged (finish with `git commit -C <hash>`
then `git rebase --continue`); Git prints line-ending warnings (`LF will be
replaced by CRLF`) that are harmless; the rates bot commits on weekdays, so
always fetch before pushing.

---

## Working with the owner

Explain things plainly — they are learning, and they asked for beginner-level
clarity while intending to get advanced. Say *why*, not just *what*. The
existing code comments are written in that voice; match it.

They write in Telugu and in English. **Reply in whichever language they used.**
Keep technical terms (A record, CNAME, regex, cache) in English, since that is
what they will see on screen.
