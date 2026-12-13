# Laundry Services — Mobile Hamburger Menu

This project extends the responsive Laundry Services hero page with a CSS-only hamburger menu for mobile screens.

## Files
- `index.html` — responsive landing page and mobile menu markup.
- `style.css` — page styling, responsive media queries, and hamburger menu behavior.
- `README.md` — project setup and implementation notes.

## How to run
1. Extract `Laundry_Services_Hamburger.zip`.
2. Open the extracted folder in VS Code.
3. Open `index.html` with Live Server, or double-click it to open in a browser.

## Hamburger menu behavior
- The hamburger button is hidden on desktop.
- It appears at screen widths of 600px and below.
- The mobile menu is positioned absolutely at the right side of the navbar.
- The menu is hidden by default.
- CSS selector `.menu-toggle:focus + .mobile-menu` displays the menu when the hamburger button receives focus.
- No JavaScript or Bootstrap is used.

## Important note about the CSS-only focus method
The menu opens when the hamburger button is focused. Since this task specifically uses `:focus` without JavaScript, it is not a persistent click-toggle: clicking elsewhere or moving focus can close the menu. For a production menu that stays open until the user closes it, use a checkbox technique or JavaScript.

## Responsive breakpoints
- Tablet: 900px and below.
- Mobile hamburger menu: 600px and below.
- Small mobile adjustments: 360px and below.
