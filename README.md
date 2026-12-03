# One String, Many Voices · Interactive embeds · Batch 01

**Eight finished, independent HTML interactions**, ready to host together in one GitHub Pages repository and insert separately into your existing ArcGIS StoryMap. The **index.html** file is a review gallery, **not** an embed.

## What's inside

* `embeds/` — eight focused HTML pages; no site-wide navigation or vertical scrollbar.
* `assets/` — resized JPG research and object images; preserve this folder when uploading.
* `index.html` — review each interactive in large, compact, or phone-sized previews.
* `EMBED_MANIFEST.csv` — filenames, recommended embed heights, and native StoryMaps elements to place before/after each module.
* `IMAGE_CREDITS_AND_RIGHTS.csv` — track rights and attribution before publication.

## Deploy with GitHub Pages

1. Create **one** public GitHub repository, for example `masinqo-exhibits`.
2. Upload the contents of this ZIP to the root of that repository **while keeping folders unchanged**. The images remain in `assets/`; each HTML module stays in `embeds/`.
3. In repository **Settings → Pages**, select **Deploy from a branch**, branch `main`, folder `/(root)`. Save.
4. After the site is published, visit `https://YOUR-USERNAME.github.io/masinqo-exhibits/` to review the complete interactive gallery.
5. Each component has its own URL, such as `https://YOUR-USERNAME.github.io/masinqo-exhibits/embeds/02-anatomy-explorer.html`.
6. In **your existing** StoryMap, use **+ Add block → Embed**, paste the *specific module URL*, choose live content if available, and set embed sizing with the recommendation from `EMBED_MANIFEST.csv`.
7. Add ArcGIS-native images, sidecars, map tours, quotes, timelines, and swipes between the HTML components.

**ArcGIS limitations:** Live HTML content may fall back to a card on phones or narrow sidecar narrative panels; test published desktop and mobile views. No HTML/CSS can force StoryMaps to show a live embed when ArcGIS's renderer disallows it. Prefer **inline Embed** for responsive components, and test sidecar placements individually.

## Interaction and media rules

* No scrollbars inside modules. Their content changes via buttons and tabs.
* Each module is complete in itself and can move to a different point of the StoryMap.
* Source links use a one-at-a-time **Sources & credits** overlay; no source-list scrolling.
* No third-party JS frameworks, web fonts, trackers, external runtime dependencies, or direct network API calls.
* User-provided object and archive images are served locally from `assets/`.
* The Gura Valley station **does not stream or host recordings**. Buttons open the original Smithsonian Folkways tracks in a new tab; embedding or redistributing those audio files would require permission.
* The image source labels and broader historical claims need editorial review before public exhibition. The Cantor catalog itself identifies 2012.226.b as **“Bow,”** not as a weapon.
* Photographs of the Cantor's loose string and bridge cannot by themselves establish a professional condition diagnosis, whether restringing is safe, or where the original was played.

## Technical details

Each HTML file includes its own CSS and JavaScript. Pages only reference images in `../assets/`, so there is no dependency on any other module. All paths are relative and work on a repository subpath. Interactive buttons are keyboard accessible, and reduce-motion support is included.

Recommended baseline: desktop embed **100% width** and **about 560–660 px height** (varies by module). Compact: about **500–590 px** height. Iframes with substantially smaller heights can clip copy because the design intentionally does not scroll.

## Recommended sequence among native content

Native cover → opening sidecar → **01 Cantor viewer** → native gallery → **02 Anatomy** → native performance video → native map tour → **03 Terminology** → **04 Gura listening** → native archive imagery → native performer gallery → **05 Playing styles** → **06 Azmari/Enzata** → native quotation and poetry → native timeline → **07 Tradition at risk** → native swipe with reworked label → **08 Preservation or isolation?** → native conclusion.

## Why this is batch 01

You approved the full eventual library but requested review **after the first eight components**. No additional future-batch components are included yet; we can use your feedback on interaction density, colors, sizes, and arrangement before continuing.
