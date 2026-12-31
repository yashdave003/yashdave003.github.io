# The typefaces

Playfair Display and Lora, both under the SIL Open Font License 1.1, downloaded on 2026-12-31 from
`https://fonts.gstatic.com/s/` (Playfair Display v40, Lora v37): the files Google Fonts served for
`Playfair Display 400;700;900` and `Lora 400;500;600;700, italic 400;600`. Each file is a variable
font that holds every weight. `web/index.html` names them, with Google's own `unicode-range` for
each, so a file is fetched only by a page that shows one of its letters.

- `*-latin`: the letters nearly every page uses. The two upright ones are preloaded.
- `*-latin-ext`: a team name typed with a letter such as č or ő.
- `lora-symbols*`, `lora-math*`: the arrows on the host's key row and a few signs.

To update: open Google's stylesheet for the two families with a current browser's user agent, and
download the `latin`, `latin-ext`, `symbols` and `math` files it names.
