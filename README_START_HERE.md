# ArcGIS StoryMaps — native editing package

**Project:** *One String, Many Voices: The Masinqo, the Chira-Wata, and the Stories Beyond a Museum Label*

**Edit your existing story here:** https://storymaps.arcgis.com/stories/9d6dc753b72e42c7aef523e9feed47fb/edit

## What this is and is not

This package provides **complete visitor-facing copy and explicit block-by-block construction instructions** for the existing ArcGIS StoryMaps story. Every prose section can be pasted into a **native, editable** StoryMaps text block. Maps, sidecars, galleries, timelines, audio links, and image comparisons can be created as native blocks. It is **not** an imported ArcGIS item and it does **not** silently change the live story: editing the logged-in story requires an authenticated browser session. It also does not bundle copyrighted Smithsonian tracks, unlicensed photos, or externally hosted custom widgets.

## Files

- `chapters/00...09...md` — exact narrative copy, grouped into native content scenes. Text under **Paste text** belongs in StoryMaps; **Native block**, **Media**, source IDs and editorial notes are instructions for the builder, not visitor-facing copy unless you choose to display a source note.
- `01_BUILD_IN_EXISTING_STORY.md` — recommended order, layout settings and how to insert blocks without erasing existing content.
- `02_MAP_TOUR_STOPS.csv` — evidence-based map tour place names, captions and research connections. **Verify Gura geocoding** manually.
- `03_MEDIA_AUDIO_MANIFEST.csv` — clickable research links, precise track metadata, rights and captions.
- `04_RESEARCH_EVIDENCE_MATRIX.csv` — unique contribution, source limitations and section mapping for each research paper/record.
- `05_BIBLIOGRAPHY_AND_SOURCE_NOTES.md` — source ID keys for the in-text references, citations, uncertainty and terminology.
- `06_EDITORIAL_AND_PUBLISHING_CHECKLIST.md` — verification, attribution, image licensing, accessibility, editorial issues.
- `07_PRESERVATION_ARGUMENT_EVIDENCE.md` — the new danger-of-loss and cultural-transmission case, with the Fasil testimony and restoration ethics.
- `08_NATIVE_BLOCK_MANIFEST.csv` — full block-by-block assembly map for easy tracking in the StoryMaps editor.
- `09_COMPLETE_EXHIBITION_TEXT.md` — one continuous, searchable collection of every final scene.
- `assets/cantor-masinqo.webp` and `assets/cantor-bow.webp` — small photographs extracted from the two **user-provided Cantor catalog PDFs**; for draft use, request originals for public exhibition.

## The user journey

**Cover** → 1 Two Objects → 2 Anatomy and Qəñət → 3 Eritrea and Chira-Wata → 4 Azmari/Enzata → 5 Performance Worlds → 6 Wax and Gold → 7 Public Voice → 8 Living Archive → 9 Rewritten Label → Bibliography.

**Eritrean representation is threaded through** the cover, naming section, Gura/Asmara map, wat'a instrument-making, guayla and kebero, recording comparison, modern Eritrean musical culture, and new museum label. Chapter 3 is wholly dedicated to Eritrea; Chapter 8 gives Eritrean sources substantial space rather than appending them to Ethiopian documentation.

## Immediate next build step

1. Open your existing ArcGIS story in the editor.
2. Duplicate the story if you want a rollback copy; otherwise preserve any useful content already in the story.
3. Set theme and cover, then build `chapters/01_TWO_OBJECTS.md` one scene at a time; follow instructions in `01_BUILD_IN_EXISTING_STORY.md`.
4. Add audio as **official linked content** first. Only create playable embeds when the source's player supports StoryMaps embedding, and do not redistribute audio without permission.
5. Save as draft and review both mobile and desktop before publishing.

**Important archival nuance:** In the 1951 *Folk Music of Ethiopia* liner notes, **“masonquo” is classified as a lyre** and **“tcherawata” as a one-string bowed fiddle**. Later sources often use *masinqo* for the bowed fiddle. The package preserves these conflicting historical labels and explicitly avoids presenting the two Gura recordings as necessarily the same organological instrument. See Chapter 3 and source IDs S08/S14–S17.


## Note on the new chapter / preservation theme

Chapter 8 now includes the **Fasil testimony from Crawley's 2020 book**, Teffera's warnings about urban musical economies, and the 2026 Eritrean article on **teaching the wat'a to younger musicians**. Chapter 9 expands the curatorial position: the detached components visible in the Cantor photograph invite examination, but the package **does not demand that a fragile original be immediately played**. It proposes fair community consultation, proper conservation assessment, a maker-led playable replica if needed, and programs sustaining the living tradition. See `07_PRESERVATION_ARGUMENT_EVIDENCE.md`.
