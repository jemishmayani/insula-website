# Insula Neurosciences website

The website of Dr Jemish Mayani. It's a static site with no database, no backend and no build step. Every page is a plain HTML file you can edit directly.

## What's inside

```
index.html              Home
about.html              About
neurosurgery.html       Neurosurgery
spine.html              Spine
conditions.html         Conditions directory
conditions/*.html       One page per condition (23)
resources.html          Patient resources
resources/*.html        One page per guide (14)
cards.html              Printable warning-sign cards
cards/*.html, *.pdf     One page and one A5 PDF per card (5)
glossary.html           A to Z of medical words (88 terms)
history.html            History of neurosurgery timeline
search.html             Full search results page
contact.html            Contact
privacy.html            Privacy policy
disclaimer.html         Medical disclaimer
404.html                "Page not found"
assets/css/style.css    All styling, including the colour palette
assets/js/main.js       Figures, search and card printing
assets/js/search-index.js  The search index (all pages and glossary terms)
assets/img/             Logo, favicon, portrait, social preview image
assets/img/atlas/       One drawing per page in two versions, -light and -dark (Insula library 3.2; BodyParts3D, CC BY 4.0)

robots.txt              For search engines, with the sitemap address
sitemap.xml             List of every page, for search engines
.nojekyll               Tells GitHub Pages to serve files as they are
```

All links between pages are relative, so the site works at a custom domain and under a GitHub repository subpath (`username.github.io/repo-name/`) without changes.

---

## Editing the December 2026 design

- **Add your own note to a guide.** Open the guide and search for `YOUR NOTE`. Write your text, then delete the first and last lines of that comment.
- **Light and dark themes.** The colours are at the top of `assets/css/style.css`: `:root` is light, `html[data-theme="dark"]` is dark. A first visit follows the device setting, and the switch in the header saves the visitor's choice.
- **Change a drawing.** Replace the two files with the same name in `assets/img/atlas/`, one ending in `-light` and one in `-dark` (transparent background).

---

## Deploying to GitHub Pages

1. Sign in to GitHub and create a new repository, for example `insula-website`. Make it **public** (Pages on private repositories needs a paid plan).
2. On the repository page, click **uploading an existing file**. Drag in **the contents of this folder**, not the folder itself, so `index.html` sits at the top level. Click **Commit changes**.
   - `.nojekyll` is a hidden file and may not upload. If it's missing, use **Add file > Create new file**, name it `.nojekyll`, leave it empty and commit.
3. Go to **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://jemishmayani.github.io/insula-website/` (the last part matches your repository name).

### Updating an already-published site
Upload the new files to the same repository. GitHub asks whether to replace existing files: accept, then **Commit changes**. The live site updates within a couple of minutes. If you still see the old version, refresh with Ctrl+Shift+R (Cmd+Shift+R on a Mac).

### When you buy a domain

1. Buy it from a registrar such as Cloudflare, Namecheap or GoDaddy.
2. In **Settings > Pages > Custom domain**, enter it (for example `www.insulaneurosciences.com`) and save.
3. At your registrar, add the DNS record GitHub shows you. For a `www` address, that's a `CNAME` record pointing to `jemishmayani.github.io`. GitHub's guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
4. Once verified, tick **Enforce HTTPS**.
5. Update the site address used for search engines and link previews. Every page's `<head>` has a canonical link, an `og:url` and an `og:image` written with the full address `https://jemishmayani.github.io/insula-website/`, and `sitemap.xml` and `robots.txt` use it too. In VS Code, use **Edit > Replace in Files** to replace `https://jemishmayani.github.io/insula-website/` with your new address (for example `https://www.insulaneurosciences.com/`, with the slash at the end) and click **Replace All**.
   If your repository has a different name from `insula-website`, do the same replacement now with your real address.

---

## Updating content

### Editing a page
Open the `.html` file on GitHub, click the pencil icon, edit the text, and commit. Text sits between tags such as `<p>...</p>` (paragraphs), `<h2>...</h2>` (headings) and `<li>...</li>` (list items). Change only the words between the tags.

### Changing the email address
Use a code editor such as **VS Code** (free). Open the folder, then **Edit > Replace in Files** (Ctrl+Shift+H, or Cmd+Shift+H on a Mac). Find `insulaneurosciences@gmail.com`, replace it with the new address, and click **Replace All**. The Instagram handle works the same way: search for `insula.neurosciences`.

### Adding details later
- **Phone number or address:** add a card on `contact.html` by copying the Instagram card block (`<div class="card contact-card">` to its closing `</div>`).
- **Training history, institution, clinical interests:** add them on `about.html` under Qualifications, copying one `<li>` row for each new line.

### Replacing the photo
Save a new photo as `portrait.jpg` (portrait shape, about 960 × 1200 pixels) and upload it to `assets/img/`, replacing the old file.

### Replacing the logo
Replace these files in `assets/img/`, keeping the **same names**:
- `logo-mark-96.png` (96 × 96, transparent background): header and footer
- `logo-mark-512.png` and `logo-mark.png`: larger copies
- `favicon-32.png` (32 × 32): browser tab icon
- `apple-touch-icon.png` (180 × 180, on a dark background): phone home-screen icon
- `og-image.png` (1200 × 630): link preview image

The "INSULA NEUROSCIENCES" wordmark beside the logo is live text in Bebas Neue, so it stays sharp at every size.

### Search, sitemap and related pages
The search index, the sitemap and the "Related pages" blocks list pages by name. When you add or remove a page by hand, also add it to `sitemap.xml` (copy one `<url>` line) and to `assets/js/search-index.js` (copy one `{...}` entry and change the title `t`, address `u`, kind `k` and summary `s`).

### Medical wording
Symptoms on this site are always linked to the range of conditions that can cause them, never to one diagnosis. For example, a sudden severe headache lists bleeding around the brain and stroke "among other causes", and a first seizure lists several causes and says it needs a same-day assessment. Keep to this when you add text.

### Adding a new condition page
1. In `conditions/`, copy an existing page, for example `brain-tumours.html`, and rename the copy.
2. Edit the title, description, headings and text. Update the "On this page" list so each link matches a section `id`.
3. Open `conditions.html`, copy one condition card (a block starting `<a class="card cond-card"`), paste it into the right group, and change its link, title and summary. Set `data-area` to `brain`, `spine`, `nerve` or `child`, and put a few search words in `data-search` in lowercase.
4. Update "Last reviewed" at the bottom of the page.

Patient guides work the same way, using `resources/` and `resources.html`.

### Changing colours
All colours are defined once at the top of `assets/css/style.css`.

---

## Animations and interactions

All of these live in `assets/js/main.js`, with their styles in `assets/css/style.css`:

- **Nerve-cell network** behind every page, top to bottom. Signals hop between cells, and the cursor or a tap fires new ones. Interactive panels, cards and the bottom navigation tiles sit above it on solid backgrounds.
- **Nervous system explorer** on the home page. Choose brain, spinal cord or nerves, or send a signal down to the foot and back.
- **"Where is the problem?" body map** on the home page. Tap the head, face, neck, arm, back, bladder or leg (or "Shaking or stiffness" and "In a baby or child") to see common symptoms, each linked to its guide. Urgent ones are marked.
- **Site search.** The magnifying glass in the header (or the `/` key) opens instant search across conditions, guides, cards, glossary terms and history. It works offline from `assets/js/search-index.js`; common words such as *sciatica*, *fits* and *TB* are matched to the right pages.
- **Warning-sign cards.** Each card page has a Print button (A5, white background, saves ink) and a ready-made PDF download.
- **Related pages** at the bottom of every condition and guide, mixing conditions, guides and cards.
- **Slipped-disc slider** on the Spine page and the slipped disc guide.
- **Insula reveal** on the home page. The opercula part as you scroll, or when the brain is tapped.
- **Condition animations**, one in every condition guide (23 in all, including the headache and brachial plexus guides):
  - Brain tumours: a growing tumour pushes the midline across
  - Brain aneurysm: a pulsing berry aneurysm, untreated, ruptured, coiled or clipped
  - Hydrocephalus: the fluid pathway in a mid-line view, blocked at the aqueduct, with a shunt or with an ETV
  - Head injury: a cross-section from the front, with extradural, acute subdural and chronic subdural bleeds and midline shift
  - Trigeminal neuralgia: V1, V2 and V3 in sequence, an artery beating against the nerve, and the felt cushion after surgery
  - Lumbar canal stenosis: an anatomical cross-section of the vertebra narrowing, plus a side view of standing versus bending forward
  - Cervical myelopathy: discs compressing the cord, before and after surgery
  - Cauda equina syndrome: a disc squeezing the nerve roots and the saddle area going numb
  - Spinal tuberculosis: a linked spine where the front of two vertebrae collapses into a hump
  - Stroke: a front-on slice with the carotid, anterior and middle cerebral arteries. A clot blocks the middle cerebral artery while a clock runs, the clot is removed, or a tiny deep artery bursts and pushes the brain across
  - Pituitary tumour: a tumour lifting the optic nerves while the outer halves of vision fade, with faint shadows that can remain after surgery. A second animation shows a side view of the head, with the endoscope passing through the nose and sphenoid sinus to the tumour
  - Neurocysticercosis: a cyst passing through its four stages, with seizure ripples spreading from it
  - Chiari malformation: the tonsils sagging through the base of the skull, fluid flow blocking, a syrinx forming, and decompression
  - Parkinson's disease: a deep brain stimulation electrode, with a spiral drawing test and tremor trace that settle when switched on
  - Carpal tunnel syndrome: a cross-section of the wrist where the nerve flattens and the fingers tingle, and the ligament is released
  - Cervical radiculopathy: choose a nerve root (C5 to C8) to see its strip of the arm light up and which movement weakens
  - Spondylolisthesis: L4 slipping forward on L5 and squeezing the nerves, then fixed with screws and rods
  - Osteoporotic spine fracture: porous bone collapsing into a wedge, then kyphoplasty: a balloon lifts the vertebra back towards its height and cement fills it
  - Craniosynostosis: a baby's skull from above, changing shape as each suture fuses early
  - Spina bifida: occulta, meningocele, myelomeningocele and the repair, in cross-section
- **Emergency boxes** carry a small siren light that alternates red and blue.
- **Navigation:** on desktop a pulse travels along the current page's underline. In the phone menu, the current page shows its own icon drawing in, and items slide in one after another.
- Numbers that count up, headings that rise in word by word, staggered cards, a soft cursor light on cards, a scroll progress bar, and gentle fades between pages.

Animations pause when the browser tab is hidden, and switch off for anyone with "reduce motion" turned on in their device settings. Every page still works with JavaScript off.

---

## Brand palette

| Colour | Hex | Used for |
|---|---|---|
| Void | `#0D1114` | Page background |
| Raised | `#171C21` | Cards, alternate sections |
| Chalk | `#E9ECEE` | Headings and primary text |
| Body text | `#C5CBD0` | Long paragraphs (a softened chalk, easier on the eyes) |
| Steel | `#8B959C` | Captions, labels, secondary text |
| Cobalt | `#7E9BFF` | Links, buttons, signals, the thread divider, brain category |
| Orchid | `#C49BE8` | Spine category, returning "feeling" signal |
| Ember | `#FF6B57` | Emergency warnings and nerve pain only |
| Gold | `#D9A521` | Logo wordmark only |

Typefaces: Bebas Neue (wordmark), Bricolage Grotesque (headings), Archivo (labels and buttons), Newsreader (body text), Space Mono (small labels and numerals).

---

## Notes

- **No tracking.** The site sets no cookies and uses no analytics. If you add analytics later, update the privacy policy.
- **Fonts** load from Google Fonts, which the privacy policy mentions. If they fail to load, the site falls back to system fonts and stays readable.
- **Before publishing,** have a senior colleague review the medical content, and check the site against your institution's social media policy and current National Medical Commission guidance.
