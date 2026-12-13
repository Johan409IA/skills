# Preference style catalog

Use this catalog to shortlist directions. It is a decision aid, not a ranking: a style is appropriate only when its content structure and tone fit the actual product. Load a style's matching source `.txt` only after it becomes a candidate or the user asks for it; inspect the corresponding `.html` selectively when implementation details matter.

| Source style | Visual grammar | Natural fit | Watch-out when adapting |
| --- | --- | --- | --- |
| `001-aurora-glass` — Aurora Glass | Night-sky color fields, translucent glass, soft gradients, ambient motion | Wellness, premium services, immersive product storytelling | Glass needs a legible backdrop; don't use blur on every surface or let motion compete with content |
| `006-brutalist-zine` — Brutalist Zine | Collage, visible grids, saturated blocks, black rules, hard shadows, oversized type | Music, culture, events, independent brands, editorial campaigns | Keep the hierarchy deliberate; hard edges and dense collage can overwhelm utility-heavy pages |
| `008-lighthouse-longform` — Lighthouse Longform | Narrow reading measure, literary serif, paper texture, marginalia, chapter-led storytelling | Essays, journalism, documentation with a narrative voice | Preserve reading comfort; avoid decorative scenes that delay or impair long-form reading |
| `010-liquid-mercury` — Liquid Mercury | Dark stage, chrome sculpture, glossy reflections, restrained editorial frame | Creative studios, audio, experimental technology, campaign heroes | High rendering cost and visual weight; use as a focal point, not a default app shell |
| `011-victorian-herbarium` — Victorian Herbarium | Specimen cards, aged paper, botanical linework, cabinet-like arrangement | Nature, archives, craft, education, heritage brands | Historical ornament can reduce scan speed; keep labels and factual content clear |
| `012-nimbus-weather` — Nimbus Weather | Atmospheric sky, adaptive glass surfaces, large weather typography, dashboard cards | Weather, travel, environmental data, context-aware dashboards | Color changes with the scene need robust contrast; never let atmosphere obscure data |
| `014-kinetic-manifesto` — Kinetic Manifesto | High-contrast typography, scroll-sequenced scenes, sparse palette, editorial motion | Creative campaigns, studios, expressive storytelling | Scroll-driven motion is not suitable for dense utility flows; provide a calm/reduced-motion path |
| `015-art-deco-hotel` — Art Deco Hotel | Symmetry, geometric ornament, gold linework, arches, period typography | Hospitality, premium venues, event and destination pages | Use ornament as framing; don't let period details make navigation or forms hard to use |
| `022-deep-sea-descent` — Deep Sea Descent | Progressive depth narrative, shifting environment, illuminated data markers | Science communication, ocean, exploration, educational storytelling | A scrolling narrative is not a substitute for fast access to reference information |
| `024-luxury-watch` — Luxury Watch | Quiet editorial layout, precise product illustration, technical details, generous space | Premium product pages, industrial craft, product storytelling | Restraint and detail are the point; avoid adding unrelated animation or clutter |
| `035-coffee-roasters` — Coffee Roasters | Warm paper grain, craft typography, hand-drawn product scenes, tactile panels | Food and drink, makers, subscriptions, independent commerce | Don't use invented origin/ingredient claims; keep purchase information and actions easy to find |
| `040-lemon-tart-recipe` — Lemon Tart Recipe | Illustrated recipe card, warm colors, step-based layout, margin notes | Recipes, food editorial, family/craft storytelling | On real recipe pages, prioritize quantities, sequence, accessibility, and print usefulness over decoration |
| `043-fashion-lookbook` — Fashion Lookbook | Editorial type, controlled palette, oversized imagery, asymmetry and horizontal storytelling | Fashion, portfolios, collection launches, visual campaigns | Horizontal desktop composition must become usable vertical/touch navigation on mobile |
| `048-claymorphism-kit` — Claymorphism Kit | Puffy forms, soft color, tactile components, playful bounce | Friendly consumer products, playful onboarding, children's/creative products | Soft shadows can weaken boundaries and contrast; avoid for serious/high-density workflows |
| `050-loader-atelier` — Loader Atelier | Dark gallery grid, numbered specimens, compact demonstrations of motion | Component galleries, motion portfolios, loading-state showcases | This is a pattern library/gallery direction, not a general landing-page or app template |
| `058-memphis-fest` — Memphis Fest | Geometric shapes, graph-paper grids, outlined blocks, hard offset shadows | Festivals, events, playful brands, creative campaigns | Pattern density needs a grid and quiet zones; don't carry every motif into functional controls |
| `068-bento-portfolio` — Bento Portfolio | Asymmetric modular grid, compact content tiles, restrained neutral base with one accent | Portfolios, personal profiles, feature summaries, overview dashboards | Unequal tile sizes can hide priority; order and mobile reflow must reflect task importance |
| `081-glitch-portfolio` — Glitch Portfolio | Monochrome base, RGB signal accents, sliced type, controlled digital noise | Digital art, experimental studios, cyber/creative campaigns | Glitch is an effect, not a content hierarchy; keep text stable, readable, and motion limited |
| `082-perfume-rosee` — Perfume Rosée | Quiet luxury, faceted product hero, blush/rose-gold palette, botanical notes | Fragrance, beauty, premium consumer products | Don't overuse pink/metallic accents or imply real product claims from demo copy |
| `085-art-nouveau-botanicals` — Art Nouveau Botanicals | Organic whiplash lines, botanical ornaments, framed poster composition | Botanical brands, tea, heritage hospitality, artisan products | Ornamental frames need responsive simplification and sufficient content space |
| `087-sketchbook-portfolio` — Sketchbook Portfolio | Paper surfaces, graphite marks, taped images, hand-drawn marginalia | Illustrators, makers, process portfolios, personal creative work | Hand-drawn style should not make controls, annotations, or project details ambiguous |
| `096-concrete-monolith` — Concrete Monolith | Severe grid, raw material texture, strong negative space, architectural diagrams | Architecture, interiors, landscape, engineering portfolios | Don't confuse heaviness with usability; keep project facts and navigation findable |

## Comparison rules

- Compare **task fit**, **brand fit**, **content fit**, and **implementation cost**; don't rank styles only by mood.
- If a candidate needs a dramatic illustration or motion technique, check whether the project has the right assets, time, and runtime budget. Offer a restrained variant if not.
- Styles may be mixed only when there is a clear hierarchy (for example, an editorial type system with a single glass surface treatment). Don't combine two complete visual grammars into an incoherent hybrid.
- When a style's original example is a landing page but the target is a working app, extract the palette, typography, shapes, and surface language; redesign navigation, density, and interaction around the app's actual tasks.

## Source files

Original prompt and implementation examples are preserved in [`examples/`](examples/). Filenames pair by numeric prefix and slug, for example `001-aurora-glass.txt` with `001-aurora-glass.html`. The `.txt` file contains both the original prompt and design notes. The `.html` file is a standalone demonstration, not a framework-neutral component library.
