# Implementation plan in the user's existing ArcGIS StoryMap

**Target story:** https://storymaps.arcgis.com/stories/9d6dc753b72e42c7aef523e9feed47fb/edit

## Before changing the story

Open the target in your signed-in ArcGIS StoryMaps editor. Make a duplicate first if existing content is substantial and you want reversibility. Preserve accurate material and usable imagery already present. Nothing here requires importing `single-file.html`: use the native ArcGIS builder, inserting one text/media block at a time.

## Theme and typography

- Canvas: neutral ivory/paper for normal reading, dark ink/charcoal for sensory breaks.
- Accent: warm clay/wood tones; prioritize contrast and legibility. Refer to `README_START_HERE.md` for the conceptual palette.
- Main title: *One String, Many Voices*.
- Subtitle: *The Masinqo, the Chira-Wata, and the Stories Beyond a Museum Label*.
- Keep body paragraphs short (roughly 55–120 words). Do not pack a 600-word essay into a sidecar panel; use successive slides.
- Story navigation: use native heading navigation; headings should exactly match the chapter headings.
- Avoid generic patterned backgrounds masquerading as regional textiles; use identifiable materials, landscapes, instruments and people with captions and permission.

## Exact sequence of native blocks

**Cover**: cover image + title + subtitle; intro text from `00_COVER_AND_READING_GUIDE.md`. The cover should show Cantor's actual object pair, not a generalized instrument illustration.

**Ch. 1 Two Objects**: docked **sidecar (3 slides)**; upload `assets/cantor-bow.webp` and `assets/cantor-masinqo.webp` as main media; the third slide presents both as a gallery or simple dual-image panel. Follow with normal text for dimensions/provenance/limitations.

**Ch. 2 Anatomy & Qəñət**: **sidecar (4 slides)** with instrument close-ups, labeled captions and one separate **4-item image/text gallery** for named modes. Optionally use the legacy self-contained anatomy explorer as one small **hosted embed only**, not the full standalone site; native still panels work without it.

**Ch. 3 Eritrea / Chira-Wata**: full-width section heading → **guided map tour** for Gura Valley and Asmara → **sidecar (4–6 slides)** using Chapter 3 text → **two official Smithsonian audio links** → **native swipe** comparing a historical 1951 transcription of the archival names to your contextual explanation. Use two native text blocks if no licensed visual source is available.

**Ch. 4 Azmari / Enzata**: 4 normal text/media blocks or **sidecar (4 slides)**. One scene should show *Azmari* vs *Enzata/zata*, one should discuss in-group argot without exposing a secret vocabulary, and one should stress Gondar-specific scope rather than projecting the identity onto Eritrea.

**Ch. 5 Performance Worlds**: immersive **sidecar (5 slides)**—wedding, bar, work/mourning/ceremony, women performers, audience participation—with distinct sources and captions. Video/audio should never autoplay loudly.

**Ch. 6 Wax and Gold**: **two-step sidecar reveal**. First: the mule/Simien story with question; second: the meaning of *name* and honor. No JavaScript required; this is fully StoryMaps editable. Add a final translation-reflection text block.

**Ch. 7 Public Voice**: 4 native text sections with small portraits or source panels; optionally add a 2003/2007 mini timeline explaining why the public event and documented later performance are different dates.

**Ch. 8 Transmission at Risk**: **native timeline** → linked Folkways album cards → gallery of recorded performer biographies → Eritrean modernity narrative → contemporary gender/continuity. Distinguish 1943 **Gura recording**, 1951 **release**, 1972 **Kimberlin recording**, and 1985 **release**. Add an optional methods accordion or a closing references section for scholarly context that is indirect.

**Ch. 9 Museum Label / Preservation Challenge**: repeated Cantor pair, **swipe comparison** if you have two appropriately designed comparison images; otherwise use side-by-side native text/sidecar slides so wording remains editable. Follow with proposed label as an editable text block, a 4-question provenance panel, and closing slide.

**Bibliography**: normal heading, text blocks organized by object records / first-hand scholarship / audio archives / interpretive context / leads still needing direct consultation. Keep the original national distinctions in recordings and source titles; do not silently modernize archival naming.

## Creating the guided map tour

Use **Map tour** in StoryMaps. Start manually and enter place names from `02_MAP_TOUR_STOPS.csv`. No route line should be drawn: the map is about **where evidence was recorded or documented**, not where the Cantor object travelled. The most important pins are Gura Valley (Eritrea), Asmara (Eritrea), Addis Ababa (Ethiopia), Gondar (Ethiopia), and Stanford (USA); Adigrat can feature Teffera's Təgray fieldwork. **Check each geocoded point** and correct it before publishing. Gura Valley is not an exact specimen provenance coordinate.

## Handling audio

Smithsonian links are source pages, not automatically portable audio files. Try StoryMaps' Embed tool with a source-provided embed URL, if officially available. If the page refuses embedding, use a **link card** pointing to the official recording. Never upload a downloaded track without verifying usage rights. Add a short transcription/description and a caption with track name, performer credit, collection, release year, track number and duration as supplied.

## Handling the Gura Valley name conflict

For the 1951 album **Tcherawata Solo (103)** is your best source-supported **bowed-fiddle** example. **Masonquo Solo (106)** should be presented as an **archival label comparison**, not automatically advertised as a second recording of the bowed masinqo. The original liner notes distinguish lyre from bowed fiddle, whereas later instrument scholarship uses *masinqo* for a bowed fiddle. Let the contradiction teach archival skepticism.

## Native accessibility and verification

- Write accessible alternative text for images: what is actually visible, not inferred community identity.
- Give audio captions/transcripts; do not rely on sound alone.
- Use meaningful section headings and link labels.
- Preview on mobile after each sidecar. Long text can overflow or be clipped in immersive panels; keep media focal points adaptable.
- Keep all images sourced, licensed and captioned. For high-resolution Cantor images contact the museum's listed image request address.
- Save the draft, check source links and ensure users can reach the credits.

## Official ArcGIS help

- StoryMaps sidecar: https://doc.arcgis.com/en/arcgis-storymaps/latest/author-and-share/add-sidecars.html
- Guided map tours: https://doc.arcgis.com/en/arcgis-storymaps/author-and-share/add-guided-tours.htm
- StoryMaps FAQ/limitations: https://doc.arcgis.com/en/arcgis-storymaps/get-started/faq.htm
- ArcGIS Help landing: https://doc.arcgis.com/en/arcgis-storymaps/
