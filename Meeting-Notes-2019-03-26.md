# March 26, 2019
## Big themes
- "What to do with complicated components? Whether to share or not?"
- Bundle size, js can be removed with babel-plugins, CSS potentially possible with custom imports

## Progress so far 

Stefano:
- Design review still needed, no designer has taken the time yet
- Webpack: do we have a good reason?
- Icon bundling is an issue, it increases the size of the CSS

Evgeny:
- Added Milkyway to Fan
- Drop in replacement for <Button> is actually not bad
  -  Some small difference: on mobile, we capitalize all letters
- Before after comparison:
  - Significant CSS size growth
  - Moderate JS bundle growth
    - Removing Library
    - Babel plugins to reduce unused functions

## Can we make this work for Fan? 
- CSS bundle sizes is something Fan cares about
- What components should live in both?
  - Evgeny brought up Footer, Navigation, Calendar
  - Example of Fan-only components:
    - Listing/Event Card

## Todos
- We should meet with designer(s)
  - Should navigation split between Fan/Host?
- Fan app to try to migrate non-Footer/Header components
- Stefano to experiment with Header/Footer host side
- Speculation
  - It could be useful for us to be able to export components from Milkyway:
    1. The way library does it
    2. Treat Milkyway Navbar as "lego"
  - Potentially shareable components we would need to export:
    - Avatar
    - Spinner, loading states
    - Icons
    - Flash message