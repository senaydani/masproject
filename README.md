# One String, Many Voices — complete ArcGIS StoryMaps embed library

**35 independent interactive HTML components** (Batch 01's 8 unchanged + 27 new modules, 09–35) designed to be hosted in a **single GitHub Pages repository** and embedded individually as ArcGIS StoryMaps content blocks.

## Deploy to your existing repository

Your working repository is `https://github.com/senaydani/masproject` and the expected gallery URL is `https://senaydani.github.io/masproject/`.

1. Download the **complete** ZIP and extract it locally. **Upload its contents**, not the ZIP itself or an enclosing folder.
2. Keep `index.html` at the repository **root**, next to `assets/`, `embeds/`, `.nojekyll`, `README.md` and the CSVs.
3. Upload via GitHub **Code → Add file → Upload files**, or copy with GitHub Desktop. Preserve the `embeds/` and `assets/` folder names and contents. Commit to `main`.
4. Visit your existing GitHub Pages gallery. The **first eight URLs are unchanged**, so any ArcGIS embeds you've already inserted will remain valid.
5. Choose an individual component in the gallery to review and click **Open this exhibit**. Use that file's URL in **ArcGIS StoryMaps → + → Embed**, with live embedded content if available.
6. Find ideal heights and **which native StoryMaps content to place between interactions** in `EMBED_MANIFEST.csv` and `STORYMAPS_ASSEMBLY_GUIDE.md`.

### URLs
- Gallery: `https://senaydani.github.io/masproject/`
- Original item: `https://senaydani.github.io/masproject/embeds/01-cantor-object-viewer.html`
- New example: `https://senaydani.github.io/masproject/embeds/24-wax-and-gold-reveal.html`

## What was built

- **Object + making:** instrument/bow pair, damaged versus assembled, comparative specimens, schematic vs actual instrument, bow contact, four named qəñət, maker's process.
- **Place + styles:** what different recording locations establish, bowing comparisons, seated/standing technique, voice/masinqo phrases and dance signaling, wat'a/chira-wat'a cultural settings.
- **People + meaning:** performance occasions, audience co-creation, women, wax-and-gold wordplay, satire and public commentary, patron/listener relationships.
- **Archive + survival:** oral transmission, 1972 recordings, archival dates, Fasil's account, cultural survival, visible Cantor condition, a proposed label, and shared stewardship.

## Preservation, sources and media

All HTML components have **no internal page navigation** and **no intended vertical scroll**. Click or tap to switch states. Their research sources are one-at-a-time overlays with previous/next buttons. Original 8 HTML embeds are intentionally unchanged.

**Important limits:** Uploaded photos are research media; their reuse rights, attribution, and depiction metadata must be verified before public publication. Smithsonian Folkways tracks are **linked**, not downloaded or redistributed. The museum photographs show a loose string and bridge, but only physical assessment can determine treatment. The visible Cantor catalog calls the companion object simply “Bow,” not “weapon.” Claims about bow pressure across ethnic groups are observations from selected performances in the 1972 liner notes, not universal ethnic categories. Museum samples do not establish the specific origin of the Cantor objects.

**ArcGIS limitation:** Responsive embedded sites can sometimes display as link cards or fall back to a still image on mobile or inside sidecar panels. Use inline Embed blocks for reliable interaction when possible, and test live StoryMaps at the actual audience device sizes.

No analytics, remote JavaScript libraries, or external CSS/font dependencies. Images reference the shared local `assets` directory. `index.html` is only a reviewer gallery; do not embed the entire gallery inside StoryMaps.
