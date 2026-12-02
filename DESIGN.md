# Design — بازار (Bazaar)

A market stall, not a boutique: the page is an indigo awning with saffron board signs, cream printed cards, and goods laid out on shelves you scroll sideways. It refuses the centred hero-plus-grid template and the white beauty card.

## Ground

- Indigo `#13206a` page, `#0c1550` for header plate and footer, both saturated; cream `#fdf3dd` is the printed surface every card and panel sits on.
- Saffron `#f2b32c` carries whole bands — the announcement, the selected shelf, the card badges — never a thin accent. Brick `#a83c22` is the second voice: price tags, errors, destructive actions.
- Text on indigo is warm cream (`#f6e9c9`) with `#b9bfe0` secondary; text on cream is ink `#111634` with `#5a5947` secondary.

## Form

- The awning: a 9px repeating saffron/brick fringe above the nav, drawn where a real shop would have it, and nowhere else.
- Offset printing blocks: the hero photograph sits in a cream mat with a saffron block behind it, displaced like a second colour plate that missed registration by a few millimetres.
- Shelves: categories and the selected shelf are horizontal `scroll-snap` rows, not grids — goods are browsed by sliding.
- Price tags are paper: brick label, rotated two degrees, on every card.
- Two self-hosted Persian voices (both SIL OFL): **Sahel** reads at 15px/1.72, and **Lalezar** shouts every heading from 26px to `clamp(32px,4.6vw,64px)`. A market board and a hand-lettered sign are different instruments, so the page uses both.
- The product detail is a poster spread: a square plate of photography at the top, the sentence ruled with a saffron bar, and specifications as two columns of printed chips.
- Controls are 5–6px corners, never pills.

## Interaction

- Cards lift and drop a saffron rule under their base on hover; the shelf tiles rise on a hard saffron shadow.
- Primary buttons shift up-left and gain a hard ink shadow, like a printed block being pulled off the page.
- The cart panel inverts the page: cream ground, saffron head bar, so the checkout reads as a paper form on the stall.

## Composition

The page is a printed poster, not a shop front with a picture in it:

- **Overlay hero** — the photograph runs edge to edge behind everything, a deep indigo wash sits over its right side, and the headline, sentence and action board across it on a saffron block with a hard offset shadow. The hero has no column beside it.
- **Sticky signage** — the catalog heading and filter row pin to the top of the viewport, like the board above a stall.
- **Two oversized plates** — the catalog is two columns of 320px posters with 19px titles, not a three-up grid of small cards; shelves above keep their own sliding rhythm.
- **Mobile reverses the stack** — the saffron board sits above the photograph instead of over it.

## Mobile chrome

Below 760px a saffron bar pins to the bottom of the viewport with the live item count and one "مشاهدهٔ سبد" action, its top edge cut by a brick rule. It retires while the cart dialog is open.

## Motion

Nothing translates under the pointer: shelves settle with a hard saffron shadow, cards warm their base rule, and photographs scale 3% inside their frame. A moving hover target traps the cursor at its edge and jitters, so the page never moves an interactive element.
## Surfaces

The overlay is a **side drawer**, not a modal: it docks to the inline-end edge, runs the full viewport height, and scrolls internally.

- **Product detail** — the photograph is pinned to the drawer's top edge, full bleed, with the copy below it and the add control under the specifications.
- **Cart** — receipt lines with dashed rules; the summary is a sticky saffron block welded to the drawer's bottom edge with stacked, full-width actions.
- **Checkout** — two columns: name and phone share a row, then city, address, and note span the drawer; the submit is a full-width block.
- **Favourites** — dashed receipt rows with a 54px plate.

