# Copilot Instructions

## Design Guide

Use these rules when designing or updating frontend UI in this repository.

- Preserve gameplay behavior and JS contracts in socops/src/main/resources/templates/game.html.
- Do not change IDs used by script logic: lobbyView, activeView, gridContainer, bingoBanner, victoryOverlay.
- Keep the board at 5x5 unless requirements explicitly change game rules.
- Keep utility-first styling in socops/src/main/resources/static/css/app.css and prefer reusable classes over inline styles.
- Maintain the retro 80s arcade-neon direction for the game screen:
  - Layered gradient backgrounds with subtle pattern/scanline texture.
  - High-contrast neon accents (cyan, pink, lime, gold) against deep dark panels.
  - Strong typographic hierarchy using non-generic display feel and uppercase labels where appropriate.
  - Cabinet-like framing for key surfaces (lobby card, board frame, modal).
- Use motion intentionally:
  - Favor one or two high-impact effects (entry reveal, victory emphasis).
  - Keep interactions responsive with short transitions (about 120-200ms).
  - Avoid excessive continuous animations that distract from gameplay.
- Mobile-first behavior is required:
  - Preserve touch-friendly targets.
  - Keep tile text readable at narrow widths.
  - Ensure board and modal remain usable on small screens.
- Accessibility baseline:
  - Keep button semantics and aria attributes intact.
  - Preserve readable contrast and avoid relying on color alone for state.

## Implementation Notes

- Preferred change targets for UI work:
  - socops/src/main/resources/templates/game.html
  - socops/src/main/resources/static/css/app.css
- Avoid backend/API contract changes for purely visual requests.
- Run validation from socops when changing behavior or structure:
  - .\\mvnw.cmd -q checkstyle:check
  - .\\mvnw.cmd clean package
  - .\\mvnw.cmd test
