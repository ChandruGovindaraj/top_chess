# Design System Document: The Grandmaster’s Study

## 1. Overview & Creative North Star: "The Silent Tactician"
The Creative North Star for this design system is **The Silent Tactician**. This is not a casual game interface; it is a high-end, editorial digital environment that mirrors the quiet, high-stakes atmosphere of a private chess club. 

To move beyond the "standard app" look, we utilize **Intentional Asymmetry** and **Tonal Depth**. Instead of a centered, rigid grid, we use expansive negative space (using the `24` and `20` spacing tokens) to allow the chess board to breathe as the singular focal point. UI elements should feel like "artifacts" placed on a dark, leather-topped desk—overlapping slightly to create a sense of curated layers rather than a flat, digital screen.

---

### 2. Colors: Tonal Atmosphere
The palette is rooted in deep charcoals and sophisticated metallics. We move away from "UI Blue" toward a "Chess Gold" (`primary`) and "Strategic Blue" (`secondary`).

*   **The "No-Line" Rule:** Direct 1px solid borders are strictly prohibited for layout sectioning. Separation must be achieved via background shifts. For example, a move-history sidebar should use `surface_container_low` against the main `surface` background.
*   **Surface Hierarchy & Nesting:** Treat the UI as physical layers. 
    *   **Base:** `surface` (#131313)
    *   **Main Containers:** `surface_container` (#201f1f)
    *   **Elevated Elements (Modals/Popovers):** `surface_container_highest` (#353534)
*   **The "Glass & Gradient" Rule:** Floating panels (like a player’s clock) should use a `surface_variant` with a 60% opacity and a 20px backdrop-blur. Apply a subtle linear gradient from `primary` to `primary_container` on winning states or CTA buttons to give them a "gold-leaf" luster.

---

### 3. Typography: Editorial Authority
We pair the architectural strength of **Manrope** for headers with the Swiss-style precision of **Inter** for data-heavy elements.

*   **Display & Headlines (Manrope):** Use `display-lg` for match results and `headline-md` for player names. The generous kerning in Manrope adds an "editorial" feel.
*   **Body & Labels (Inter):** Use `body-md` for the move notation (e.g., *1. e4 e5*). Use `label-sm` in all-caps with 0.05em letter-spacing for technical metadata like ELO ratings.
*   **Hierarchy Tip:** Contrast `on_surface` (soft white) with `on_surface_variant` (muted tan) to distinguish between primary actions and secondary info without changing font size.

---

### 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are replaced by "Ambient Lifts."

*   **The Layering Principle:** To "lift" a card, place a `surface_container_high` card onto a `surface_container_low` background. The difference in hex value provides a natural, soft elevation.
*   **Ambient Shadows:** For floating elements (e.g., a piece promotion picker), use a very large blur (32px) with `on_background` at 4% opacity. This mimics a soft gallery light hitting the object.
*   **The "Ghost Border" Fallback:** If a distinction is absolutely required for accessibility, use the `outline_variant` token at **15% opacity**. It should be felt, not seen.

---

### 5. Components: Precision Artifacts

#### Buttons (The Strategic Trigger)
*   **Primary:** Background `primary` (#e9c176), text `on_primary`. Shape: `md` (0.375rem). Use a subtle inner glow (1px top-down) using `primary_fixed` at 20% opacity.
*   **Secondary:** Ghost-style. No background. `outline` text color. On hover, transition to `surface_container_highest`.

#### The Chess Board & Pieces
*   **Board Squares:** Do not use pure white/black. Use `surface_container_highest` for dark squares and `on_surface_variant` for light squares.
*   **Active Selection:** Use a soft "glow" using `tertiary_container` with a blur, rather than a thick border.

#### Cards & Lists (Move Notation)
*   **Forbid Dividers:** Move history lists must never use horizontal lines. Use the `spacing-1.5` (0.5rem) to separate entries. 
*   **Active Row:** The current move should be highlighted by shifting the background to `surface_bright` and changing text to `primary`.

#### Chips (Game Tags)
*   **Variants:** Use `md` rounding. Background `surface_container_low`. Text `on_surface_variant`. 
*   **Usage:** For "Blitz," "Ranked," or "Grandmaster" tags.

---

### 6. Do’s and Don’ts

**Do:**
*   **Do** use `24` (8.5rem) spacing for outer page margins to create a "gallery" feel.
*   **Do** use `secondary_container` (Strategic Blue) for subtle highlights, such as the "last move" indicator.
*   **Do** ensure all interactive elements use the `md` (0.375rem) corner radius for a "friendly precision."

**Don’t:**
*   **Don’t** use high-contrast white (#FFFFFF). Always use `on_surface` (#e5e2e1) to reduce eye strain during long matches.
*   **Don’t** use standard "Success Green" or "Error Red" at 100% saturation. Use the muted `error` (#ffb4ab) and `tertiary` (#b0c6f9) tokens to maintain the sophisticated mood.
*   **Don’t** crowd the board. The board is the "Hero." All other UI elements are "Supporting Cast."