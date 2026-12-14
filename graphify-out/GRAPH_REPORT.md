# Graph Report - 893-portfolio  (2026-12-14)

## Corpus Check
- Corpus is ~972 words - fits in a single context window. You may not need a graph.

## Summary
- 70 nodes · 90 edges · 11 communities (10 shown, 1 thin omitted)
- Extraction: 64% EXTRACTED · 33% INFERRED · 2% AMBIGUOUS · INFERRED: 30 edges (avg confidence: 0.8)
- Token cost: 713,587 input · 0 output

## Community Hubs (Navigation)
- Image Viewer Script
- 893 Gothic Logo
- 893 ASCII Monogram
- Diucón Bird Poster
- Site Navigation & Archive
- Libreta1 Dithered Vortex
- Libreta2 Blurred Notebook
- Pajarito Dithered Bird
- Poste Japanese Street Photo
- Page Shell & Branding
- Hero Section

## God Nodes (most connected - your core abstractions)
1. `index.html — 893.studio Archivo gráfico` - 13 edges
2. `Diucón.png` - 10 edges
3. `893.png` - 10 edges
4. `libreta1.png` - 9 edges
5. `pajarito.png` - 9 edges
6. `poste.png` - 8 edges
7. `ascii-art (1).png` - 8 edges
8. `libreta2.png` - 8 edges
9. `Archivo de proyectos (project grid)` - 8 edges
10. `Caligrafía gótica` - 4 edges

## Surprising Connections (you probably didn't know these)
- `libreta1.png` --references--> `Bright swirling, glossy form at the center (subject unclear, possibly a rose-like spiral)`  [AMBIGUOUS]
  index.html → libreta1.png
- `libreta2.png` --references--> `Fragmentary central lettering (reads roughly 'HE', AMBIGUOUS)`  [AMBIGUOUS]
  index.html → libreta2.png
- `Diucón.png` --references--> `Diucón bird (Xolmis pyrope, Chilean tyrant flycatcher)`  [INFERRED]
  index.html → Diucón.png
- `Diucón.png` --conceptually_related_to--> `Graphic design poster (portfolio piece)`  [INFERRED]
  index.html → Diucón.png
- `893.png` --conceptually_related_to--> `Personal brand mark / logo for 893 portfolio`  [INFERRED]
  index.html → 893.png

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Lightbox viewer interaction (trigger links, dialog, script)** — index_data_viewer_attribute, index_image_viewer_dialog, script [INFERRED 0.85]
- **Archive filtering (filters, grid, result count, script)** — index_category_filters, index_project_archive, index_result_count, script [INFERRED 0.85]
- **893 monogram variants** — 893, ascii_art_1, libreta1, index_893_monogram [INFERRED 0.75]

## Communities (11 total, 1 thin omitted)

### Community 0 - "Image Viewer Script"
Cohesion: 0.20
Nodes (9): data-viewer / data-title trigger links, Image viewer dialog (#viewer), count, filters, grid, image, projects, viewer (+1 more)

### Community 1 - "893 Gothic Logo"
Cohesion: 0.33
Nodes (7): 893.png, Blackletter / gothic calligraphic numerals, Personal brand mark / logo for 893 portfolio, Custom lettering with sharp flourishes and thorn-like terminals, High-contrast monochrome palette (white on black), Streetwear / tattoo / metal-inspired aesthetic, Pieza destacada — Diucón

### Community 2 - "893 ASCII Monogram"
Cohesion: 0.33
Nodes (7): ascii-art (1).png, Numerals 893 (brand mark), ASCII art (glyphs built from @ % + = characters), Blackletter / gothic typography, Monochrome grey-on-white minimal aesthetic, Portfolio logo / identity artwork, 893 Monograma

### Community 3 - "Diucón Bird Poster"
Cohesion: 0.33
Nodes (7): Diucón.png, Repeated blackletter (gothic) 'Diucón' typography, Diucón bird (Xolmis pyrope, Chilean tyrant flycatcher), Halftone / dithered screen-print texture, Graphic design poster (portfolio piece), Limited red, black and grey palette, Highlighted red eye focal point

### Community 4 - "Site Navigation & Archive"
Cohesion: 0.29
Nodes (7): Category filters (Todo/Letra/Imagen/Experimentación), Google Fonts (UnifrakturMaguntia, DM Sans), Caligrafía gótica, Navegación principal (header nav), Archivo de proyectos (project grid), #result-count live status, El estudio — Entre la tinta y el píxel

### Community 5 - "Libreta1 Dithered Vortex"
Cohesion: 0.33
Nodes (7): Trama / Semitono, libreta1.png, 1-bit dithering / halftone black-and-white rendering, Bright swirling, glossy form at the center (subject unclear, possibly a rose-like spiral), Concentric rings forming a tunnel or vortex with a dark central opening, Portfolio artwork / notebook (libreta) visual piece, Retro lo-fi / early-computer graphics aesthetic

### Community 6 - "Libreta2 Blurred Notebook"
Cohesion: 0.33
Nodes (7): libreta2.png, Experimental / abstract visual art for portfolio, Fragmentary central lettering (reads roughly 'HE', AMBIGUOUS), Dark hexagonal tunnel / void motif, High-contrast monochrome photography, Notebook (libreta) as subject, Radial / spin blur effect

### Community 7 - "Pajarito Dithered Bird"
Cohesion: 0.40
Nodes (6): pajarito.png, High-contrast black-and-white monochrome palette, 1-bit halftone / dither texture effect, Naturalist / vintage bird-illustration source style with cloudy sky backdrop, Decorative visual asset for portfolio site, Small songbird (flycatcher/phoebe-like) perched in profile with pale throat and dark back

### Community 8 - "Poste Japanese Street Photo"
Cohesion: 0.40
Nodes (6): poste.png, Halftone dot-screen treatment (1-bit black/white, print/zine aesthetic), Vertical Japanese characters and stickers on the pole (text partly illegible), Japanese urban street scene (pavement, curb, drain covers, building wall), Urban street photography / found-object visual style, Bent white street/utility pole as central diagonal subject

### Community 9 - "Page Shell & Branding"
Cohesion: 0.40
Nodes (4): index.html — 893.studio Archivo gráfico, 893.studio, 893-portfolio (README), styles.css

## Ambiguous Edges - Review These
- `libreta1.png` → `Bright swirling, glossy form at the center (subject unclear, possibly a rose-like spiral)`  [AMBIGUOUS]
  libreta1.png · relation: references
- `libreta2.png` → `Fragmentary central lettering (reads roughly 'HE', AMBIGUOUS)`  [AMBIGUOUS]
  libreta2.png · relation: references

## Knowledge Gaps
- **29 isolated node(s):** `893-portfolio (README)`, `893.studio`, `styles.css`, `Hero section — El trazo. La huella.`, `#result-count live status` (+24 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 37 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `index.html — 893.studio Archivo gráfico` connect `Page Shell & Branding` to `Image Viewer Script`, `893 Gothic Logo`, `893 ASCII Monogram`, `Diucón Bird Poster`, `Site Navigation & Archive`, `Libreta1 Dithered Vortex`, `Libreta2 Blurred Notebook`, `Pajarito Dithered Bird`, `Poste Japanese Street Photo`?**
  _High betweenness centrality (0.554) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `Diucón.png` (e.g. with `Diucón bird (Xolmis pyrope, Chilean tyrant flycatcher)` and `Graphic design poster (portfolio piece)`) actually correct?**
  _`Diucón.png` has 3 INFERRED edges - model-reasoned connections that need verification._
- **What connects `893-portfolio (README)`, `893.studio`, `styles.css` to the rest of the system?**
  _29 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Archivo de proyectos (project grid)` connect `Site Navigation & Archive` to `893 Gothic Logo`, `893 ASCII Monogram`, `Libreta1 Dithered Vortex`, `Libreta2 Blurred Notebook`, `Pajarito Dithered Bird`, `Poste Japanese Street Photo`?**
  _High betweenness centrality (0.197) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `893.png` (e.g. with `Personal brand mark / logo for 893 portfolio` and `Streetwear / tattoo / metal-inspired aesthetic`) actually correct?**
  _`893.png` has 2 INFERRED edges - model-reasoned connections that need verification._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `libreta1.png` and `Bright swirling, glossy form at the center (subject unclear, possibly a rose-like spiral)`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._
- **What is the exact relationship between `libreta2.png` and `Fragmentary central lettering (reads roughly 'HE', AMBIGUOUS)`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._