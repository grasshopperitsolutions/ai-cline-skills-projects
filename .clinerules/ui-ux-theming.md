## Brief overview
This rule captures the preferred approach for UI/UX design across all projects, ensuring a consistent, polished look with theming support and proper layout structure.

## Layout structure
- Every project must include a persistent **header** and **footer** that appear on all pages/routes.
- The header should contain navigation links and a theme toggle button.
- The footer should include relevant links, copyright information, and any other global footer content.
- Use CSS or a layout component to keep the footer pinned to the bottom of the viewport when page content is short (e.g., `display: flex; flex-direction: column; min-height: 100vh` on the root container).

## Dark and light mode theming
- Every project must support **dark mode**, **light mode**, and **system preference mode** (follows the user's OS-level `prefers-color-scheme` setting).
- Use CSS custom properties (CSS variables) to define color tokens for both themes (e.g., `--color-background`, `--color-text`, `--color-primary`, `--color-surface`, etc.) and toggle them via a `data-theme` attribute on the `<html>` or root element — or via a class like `.dark` / `.light`.
- Provide a theme toggle button (typically in the header) that cycles through: `system` → `light` → `dark` → `system` (or a similar UX pattern).
- Persist the user's theme choice in `localStorage` so it survives page reloads.
- When in `system` mode, listen for changes to `prefers-color-scheme` via `matchMedia` and apply the appropriate theme without a page refresh.

## Smooth UI/UX
- Use smooth CSS transitions for theme changes (e.g., `transition: background-color 0.3s ease, color 0.3s ease` on `body` or root element) so switching between dark and light mode feels fluid.
- Avoid jarring layout shifts; use proper CSS sizing, `box-sizing: border-box`, and stable layout techniques.
- Apply subtle hover/focus effects on interactive elements (buttons, links, inputs) for a polished feel.
- Ensure adequate color contrast in both themes for accessibility.

## Implementation pattern
- Create a custom hook (e.g., `useTheme` in `src/hooks/useTheme.ts`) that manages the current theme state, persists to localStorage, and applies the correct `data-theme` attribute.
- Include a `ThemeProvider` context component that wraps the app and provides the current theme and a toggle function to all children.
- Define theme token values as CSS custom properties in `index.css` or a dedicated `src/styles/themes.css` file under `:root` (light) and `[data-theme="dark"]` (dark) selectors.