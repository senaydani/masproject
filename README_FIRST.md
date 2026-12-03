# Review collection — eight new HTML interactions

Approved concepts 1–9. **Concept 2 (Anatomy of a Masenqo) was already integrated into StoryMaps**, so it is not duplicated here. The other eight are newly built from scratch. All 8 contain original SVG diagrams, typography, or interactive data rather than recycled source photos.

## What to review
1. Open `index.html` and click each of the eight cards. Use the `Frame` dropdown to test sidecar and mobile layouts.
2. Nothing has been changed in your GitHub repository or ArcGIS StoryMap.
3. If you want to host a public preview, extract the ZIP and upload the **contents** to a *new* `review-v2/` folder at the root of `senaydani/masproject` (do not replace existing `/embeds/`). Your review gallery should then be at `https://senaydani.github.io/masproject/review-v2/`.
4. After approval, choose which modules you want placed into the StoryMap; you can then move individual files to your final `/embeds/` location without changing their internal dependencies.

## Key factual qualifications
- `01`: Text-only transcription of October 1, 2026 Cantor CDWA Lite XML from the user; no screenshot or original Wayback permalink was supplied. “Weapon” is `<cdwalite:style>`, not the work-type field or necessarily the public object label. Later revision dates alone do not reveal causes.
- `03`: Bow simulation is **conceptual**; its motion/pressure sliders are not a calibrated acoustic or ergonomic model.
- `04`: Descriptions are limited to comparative *performances in Kimberlin's study*. The Tigrinya entry explicitly avoids inferring one standardized technique.
- `05`: Five intervals in cents are transcribed from the UNESCO album booklet, referencing Kimberlin (1976), approximate rather than exact tuning prescriptions. The tones are generated synthetically with Web Audio and **are not archival performances**.
- `06`: Track 103 and 106 metadata are from the official Smithsonian album listing. Official album page is linked, audio not copied. Instrument labels are not reconciled without evidence; performers not named in album list.
- `07`: Diagram based on roles in Teffera's and Kawase's documented performance examples; it is a conceptual synthesis, not a depiction of a single event.
- `08`: Poem and interpretation from Kawase’s original publication p. 66 (English translation, Case 8). Amharic orthography is preserved as in the supplied translation.
- `09`: Three care methods are curatorial proposals, not official Cantor commitments. No recommendation to operate on the historical original.

## Sources for native StoryMaps bibliography
- Cantor Arts Center. `2012.226.a` and `2012.226.b` collections records, and researcher's supplied October 1, 2026 XML transcription.
- Kimberlin, Cynthia Tse. *Ethiopia: Three Chordophone Traditions*. Recordings made 1972, UNESCO Collection, liner notes, available via Smithsonian Folkways: https://folkways.si.edu/ethiopia-three-chordophone-traditions/world/music/album/smithsonian
- Smithsonian Folkways. *Folk Music of Ethiopia*. Folkways FW04405 (1951). Tracks 103 *Tcherawata Solo (Eritrea)* (01:11) and 106 *Masonquo Solo (Eritrea)* (02:00), https://folkways.si.edu/folk-music-of-ethiopia/islamica-world/album/smithsonian
- Kawase, Itsushi. *An Analysis of the Occupational Functions of the Azmari* (English translation supplied), original pp. 43–69; original p. 66 Case 8 for the poem and gloss.
- Teffera, Timkehet. *The Masinqo: Its Meaning, Role and Its Multi-Functionality in Song and Dance*. *Studia Instrumentorum Musicae Popularis IV*, pp. 295–316 (publication-year variants appear in source listings). For the 1997/2006 wedding observations and participatory song.

## Accessibility / implementation
- Standalone, no external JavaScript libraries or CSS.
- SVG diagrams and interfaces are keyboard-accessible when interactive.
- No bottom footer or 'Sources & credits' button; credits should be in StoryMaps adjacent captions or bibliography.
- Source files are text and SVG; source audio remains at Smithsonian.
- Suggested iframe heights: desktop ~540–590px, sidecar 550–650px, mobile ~670–760px. Review in your own StoryMaps sidecar before final placement.
