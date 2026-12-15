---
name: spectrum
description: Helps choose and implement a distinctive visual direction for landing pages, web apps, dashboards, portfolios, and product interfaces. Use when a user asks what design fits a project, wants style options, names a visual preference, or asks to apply one of the included styles. Inspects the existing stack, design system, and user assets, then adapts the chosen direction instead of copying a standalone demo.
---

# Spectrum

Use this skill to make a visual direction fit the product—not to decorate every project with the same signature look. The included style collection is a source of concrete design knowledge, not a set of page templates.

## Operating principles

- **User intent outranks the catalog.** Honor an explicit style, reference, brand, or dislike. Recommend from the collection only where it helps; don't force a catalog style onto a clear brief.
- **Fit beats novelty.** Choose for audience, task, content, product trust, and brand—not because an effect looks impressive in isolation.
- **The project is the implementation source of truth.** Keep its framework, routes, behavior, components, tokens, and conventions unless the user asks to change them.
- **User assets outrank generated decoration.** Prefer the user's real logo, product imagery, icons, and brand fonts where relevant. Never replace or invent a brand asset to imitate an example.
- **Borrow principles, not demo contents.** Preserve a style's visual grammar while replacing fictional copy, data, names, and sections with the project's real content.

## Workflow

### 1. Establish the brief and scope

Identify the target page/component, its job, primary audience, important content, and whether the user wants advice, a visual proposal, or implementation. Ask only for information that would materially change the direction. If the user says “choose for me,” make the decision; don't turn the work into an interview.

Inspect the relevant project area before proposing implementation: framework and styling approach, existing design tokens/components, current UI patterns, responsive behavior, and available user assets. Search the project for likely assets (logos, photos, illustrations, icons, and fonts) before deciding that new artwork is needed. Don't dump an unrelated whole-repository audit into the response.

If the user supplies a screenshot, prototype, or image, handle it within Spectrum: extract its hierarchy, palette roles, shapes, density, and motion as visual evidence; treat unmeasurable details as estimates, and keep the project's content, behavior, and real assets. Do not invoke or depend on another design skill, and never treat reference copy or data as product facts.

### 2. Choose a direction

Read [the style catalog](references/preferences/catalog.md) before recommending from the collection.

Use hard constraints as vetoes, then compare remaining directions by: (a) task and audience, (b) brand fit, (c) content density and information hierarchy, and (d) implementation cost, responsiveness, and accessibility. Do not use numerical scores; explain the decisive trade-off.

Choose through this branch:

- **The user names a style:** honor it. If it conflicts with a product constraint, explain the conflict and adapt the style rather than silently overriding the preference.
- **The user asks for options or has no preference:** offer up to three genuinely distinct candidates—one recommendation and at most two alternatives—with product-specific fit and one meaningful trade-off each. Ask before a broad redesign unless the user also asked you to proceed.
- **The user delegates the choice or says to proceed:** select the strongest fit and continue; don't ask for approval just to repeat that decision.
- **No catalog style fits:** propose a bespoke direction based on the brief and project. Borrow a specific trait from the nearest example only if it helps, and label the direction as custom instead of forcing a catalog name.
- **The change is a small component tweak:** retain the established project direction; don't reopen style selection.

### 3. Load style references selectively

The paired original prompts and standalone HTML implementations live in `references/preferences/examples/`.

- The catalog is enough for initial comparison. Do not load every prompt or demo just to make a shortlist.
- For a style the user named or selected, **read its matching `.txt` in full before writing the design direction**. Treat its prompt as the design brief—not just a mood reference. Extract its composition, section structure, palette, typography, visual motifs, signature details, interactions, responsive behavior, and reduced-motion treatment. Separate these from fictional content and standalone-demo restrictions.
- **Before implementing that style, inspect its matching `.html` as the implementation reference.** Use its outline and relevant line ranges to trace the page hierarchy, visual details, component markup, styling, interaction/state logic, responsive layout, and motion choices that correspond to the prompt. For a large demo, inspect every relevant section/state being adapted; don't stop at the first viewport or one isolated technique. Do not load unrelated demos.
- Before coding, make a short mapping from the prompt to the project: each distinctive design element or interaction → the existing page/component where it belongs → implement, adapt, or omit with a brief reason. Use the HTML to guide how to realize those elements in the project's stack.
- Use the HTML as a concrete design and implementation reference, not as a drop-in page. Preserve its visual signature and important details where they fit; translate markup, CSS/SVG/Canvas techniques, and interactions into the project's framework, components, content, and conventions. Do not reduce the chosen style to only its colors and fonts.

The source prompts include collection-wide constraints for standalone, offline HTML demos. **Do not inherit those constraints automatically**: inline-only CSS/JS, no dependencies, no network resources, fictional sample data, and single-file delivery apply only when the user independently requests them. In an application, use its existing stack and real content.

### 4. State a compact design direction

For a recommendation-only request, use this compact output:

- **Recommendation:** style or custom direction, with the product-specific reason.
- **Trade-off:** the main risk and how to contain it.
- **Alternatives:** up to two, and the condition under which each is preferable.
- **Assets and constraints:** relevant user assets, project conventions, or unknowns that affect the choice.

Before a broad implementation, summarize the chosen direction in a few bullets: style reference (if any), palette roles, typography character, layout/hierarchy, image or illustration approach, motion level, and how existing assets/tokens will be used. Mention any material trade-off (for example, a dense dashboard may need a restrained version of a highly expressive style).

Keep this as a lightweight alignment aid, not a long design-spec round trip. If the user already specified the direction and implementation, state the interpretation briefly and continue. Don't make edits while asking the user to choose among materially different directions.

### 5. Adapt and implement

- Implement the prompt-to-project mapping: carry over the selected style's defining composition, motifs, and relevant interactions—not just its palette—while adapting sections and behavior to the product's real tasks. If a defining feature cannot fit, adapt it to an equivalent or omit it with a reason.
- Map the direction onto existing tokens and components first. Extend the established token system in its existing home; do not scatter new literals or create a parallel design system.
- Preserve routes, data, copy meaning, forms, and interaction behavior. Restyle them; do not silently remove functional UI to make the reference easier to imitate.
- Use the user's actual assets where they fit. Preserve aspect ratio and intended cropping. If an asset is missing, ask only when it is essential; otherwise use a restrained, clearly intentional fallback made with the project's existing capabilities.
- Keep a coherent hierarchy: one dominant visual idea, supporting surfaces, and a limited accent system. Do not stack several catalog aesthetics or effects without a reason.
- Make the design responsive for the project's supported viewports. Adapt composition—not just shrink desktop—for narrow screens and touch.
- Keep controls keyboard-usable, focus visible, text readable, and motion respectful of `prefers-reduced-motion`. Effects must not obscure content or block the primary task.
- Add dependencies or external assets only when justified by the project and task. Never add them merely because a demo used them.

### 6. Verify and report

Before using a browser or other visual tool, do a **code-level consistency pass** on the changed components. This pass is mandatory and needs no external tool:

- Identify how light and dark themes are selected (`data-theme`, classes, media queries, or tokens); trace the foreground, surface, muted, border, and accent roles in both themes. Check for stale hard-coded colors or opacity that only works in one theme.
- Inspect icons in both themes: verify SVG `fill`/`stroke`, CSS masks, opacity, and surrounding surface use the correct theme-aware color. Prefer existing semantic tokens or `currentColor` where appropriate; don't alter the user's original asset unnecessarily.
- Inspect form controls in both themes, especially the closed `select`, selected value, chevron, and opened options list. Check option text against its background, plus selected, hover, focus, placeholder, and disabled states. Don't assume the trigger's styling also fixes the popup list.
- Check visible labels, helper text, separators, and focus indicators around those controls. Correct mismatches at the token/component source so every instance benefits.
- Native select popups may be partly controlled by the browser or operating system. Inspect the project's authored `select`/`option` styles and `color-scheme`; don't promise identical cross-platform rendering or replace a native control with a custom one without a product need. If the popup cannot be verified from source alone, state that limitation rather than claiming visual verification.

Then run the most relevant checks available for the changed surface: project lint/typecheck/tests as appropriate, followed by the project's browser-testing workflow if available for visual behavior and responsive layout. Check the first viewport, narrow layout, key interactions, and reduced-motion behavior when the change includes motion. Don't claim checks you did not run.

In the final response, briefly state the selected direction, how user assets/project conventions were handled, what changed, and the validation run. Mention any unavailable assets or meaningful compromises.

## NEVER

- NEVER choose a style by name alone when the product task or user's explicit preference contradicts it; the reason is that a visually coherent page can still be wrong for its users.
- NEVER copy the demo's fictional identity, text, prices, reviews, metrics, or claims into a real project; demo content is not product truth.
- NEVER paste a standalone example over an app page; its inline structure, demo data, and interaction assumptions can break the project's stack and behavior.
- NEVER ignore existing user assets or replace them with generated lookalikes; that erases brand identity and can misrepresent the product.
- NEVER add motion, canvas, shader, audio, or hover-only behavior just because the reference has it; include an effect only when it improves comprehension or supports the chosen direction.
- NEVER sacrifice contrast, keyboard access, touch usability, or reduced-motion support for visual fidelity.
- NEVER leave icons or select-option text with colors that only contrast in one theme; the open options list and its selected/focus states count as part of the control, not browser chrome to ignore.
- NEVER change routes, business logic, data contracts, or unrelated components during a visual redesign.
