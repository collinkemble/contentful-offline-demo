# Contentful Offline Demo

A self-contained, offline click-through demo of the Contentful web app, rebuilt as real HTML/CSS (text stays text, the layout is responsive).

## Run it
Double-click `index.html`. You don't need a server, internet connection or login.

## Pages
| # | Page | Source screenshot |
|---|------|-------------------|
| 1 | Content > All entries | `reference/01-all-entries.png` |
| 2 | Entry editor: Northern Trail Outfitters home (opens from row 2 on page 1; the back arrow returns) | `reference/02-nto-home-entry.png` |
| 3 | Live Preview (opens from "Open Live Preview" on page 2; X closes it). Outlined elements show a solid outline and a fading "Edit" tag on hover | `reference/03-live-preview.png`, `reference/03-live-preview-hover.png` |
| 4 | Live Preview, "Adventure Awaits" banner sidebar (opens from the Edit tag on the hero headline; the back arrow returns to the entry fields) | `reference/04-hero-sidebar-1..3.png` |
| 5 | Video > Add content menu > "Add existing content" opens the Add existing entry window (Esc, X or clicking outside closes it) | `reference/05-add-content-menu.png`, `reference/05-add-existing-entry.png` |

## Status
- [x] Page 1: All entries
- [x] Logo + favicon (cropped from the source screenshot)
- [x] Page 2: Northern Trail Outfitters home entry
- [x] Page 3: Live Preview with hover-to-edit outlines
- [x] Page 4: Hero banner sidebar
- [x] Page 5: Add content menu + Add existing entry window
- [x] Selecting the Adventure Awaits video: fills the Video field and fades the banner photo into the hero video (streamed from its hosted link)
- [x] Language menu: French (France) translates the preview site and sidebar labels
- [x] AI star on Heading > Translate: animated "Translating..." then "L'aventure vous attend" with the How did AI do? bar (undo reverts)
- [x] Back to English restores the English heading (French translation is kept)
- [x] Mobile preview: the preview animates down to a 375px phone frame and the site switches to its mobile layout (Desktop button animates back)
- [ ] More pages
- [ ] Click path between pages and typed-in fields

## Presenting with the keyboard
Use → to advance through the demo in order and ← to step back. You can mix clicks and arrow keys.

1. All entries
2. Northern Trail Outfitters home (entry)
3. Live Preview
4. Edit tag on "Adventure Awaits"
5. Hero banner sidebar
6. Video > Add content menu
7. Add existing entry window
8. Adventure Awaits video added (banner plays the video)
9. Language menu open
10. French (France)
11. AI star menu on Heading
12. Translate ("Translating..." then "L'aventure vous attend")
13. Back to English
14. Mobile preview
15. X closes Live Preview and returns to the entry

→ on the last step resets everything and starts over.

## Hosting (Heroku)
The repo includes a tiny Node server with no dependencies (`server.js`, `package.json`, `Procfile`), so Heroku detects it as a Node.js app and serves `index.html` at the app's root URL. The page itself still works offline when you double-click `index.html`.

## Offline version
`offline/contentful-demo-offline.html` is the same demo with the hero video built into the file (about 4 MB). Double-click it to run it with no internet connection.
