# Copilot Instructions for This Codebase

## Overview
This project is a simple static website consisting of three main files:
- `index.html`: The main HTML file, likely containing the structure and content of the site.
- `style.css`: Contains all the CSS for layout, theming, and component styling.
- `script.js`: Handles any client-side interactivity or DOM manipulation.

## Architecture & Patterns
- **Single Page Structure**: All UI and logic are contained within the three files. There are no frameworks or build tools.
- **CSS Organization**: Styles are grouped by component/section (e.g., `.navbuttons`, `.home`, `.secdays`, `.weekdays`).
- **Class Naming**: Uses descriptive, lower-case class names with no BEM or utility frameworks.
- **No External Dependencies**: No package manager or external libraries are present.

## Developer Workflows
- **Edit and Refresh**: Make changes directly to `index.html`, `style.css`, or `script.js` and refresh the browser to see updates.
- **No Build Step**: There is no build, test, or deployment automation. All files are static and can be opened directly in a browser.
- **Debugging**: Use browser developer tools (F12) for inspecting elements, styles, and JavaScript errors.

## Project-Specific Conventions
- **Styling**: 
  - Uses `flex` layouts for navigation and main sections.
  - Color scheme is dark-themed with specific color choices (e.g., `rgb(29, 28, 28)`, `white`, `purple`).
  - Button hover states invert colors for emphasis.
- **Responsiveness**: Some use of `vw` and `vh` units, but no explicit mobile/responsive breakpoints are defined.
- **No Comments or Documentation**: Code is self-explanatory and minimal.

## Key Files
- `index.html`: Main structure and content.
- `style.css`: All visual styling and layout rules.
- `script.js`: Any dynamic behavior (not shown, but assumed standard DOM scripting).

## Example Patterns
- To add a new section, update `index.html` and add corresponding styles in `style.css`.
- To style a button, use or extend the `.stylishbtn` or `.pcbtn` classes.

## Integration Points
- No backend, API, or external service integration.
- No asset pipeline or image optimization—add assets directly if needed.

---

**For AI agents:**
- Focus on direct, in-place edits to the three main files.
- Do not introduce frameworks, build tools, or external dependencies unless explicitly requested.
- Maintain the existing class naming and styling conventions.
- Keep all code changes minimal and easy to review.
