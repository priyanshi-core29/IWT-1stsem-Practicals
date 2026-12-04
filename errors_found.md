# Experiment 20 (Lab 39-40) - Errors found and fixed
**Name:** Priyanshi Jain | **Roll No:** 2610990620

Tools: Chrome DevTools (F12 -> Console / Elements / Network) and https://validator.w3.org (HTML), https://jigsaw.w3.org/css-validator (CSS).

| # | Error in buggy.html | Fix in fixed.html |
|---|---|---|
| 1 | `<html>` has no `lang`; no `<meta charset>` / viewport | Added `lang="en"`, charset and viewport meta |
| 2 | `<title>` not closed | `</title>` added |
| 3 | CSS: missing `;` after `padding: 10px` | `padding: 10px;` |
| 4 | CSS: `widht` (typo) | `width` |
| 5 | CSS: `background-colour` (wrong property) | `background-color` |
| 6 | Link `home.htm` (file does not exist) | `#home` anchor |
| 7 | Link `#abut` does not match id `about` | `#about` |
| 8 | `https//` missing colon in URL | `https://` |
| 9 | `<h2>About<h2>` closing tag wrong | `</h2>` |
| 10 | `<p>` and `<li>` not closed | Closed properly |
| 11 | `<img>` has no `alt` | Added meaningful `alt` |
| 12 | `value=Send` without quotes | `value="Send"` |
| 13 | Input without `<label>` | Added label with `for`/`id` |
| 14 | `</buton>` misspelled; button without type | `</button>`, `type="button"` |
