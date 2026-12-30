# Contentful Offline Demo

A self-contained, offline click-through demo of the Contentful web app, rebuilt as real HTML/CSS (text stays text, the layout is responsive).

## Run it
Double-click `index.html`. You don't need a server, internet connection or login.

## Pages
| # | Page | Source screenshot |
|---|------|-------------------|
| 0 | Full-screen site preview: the whole NTO homepage (hero, New Season products, Power Every Pedal, Small Gear Big Imact, Outfitted for freedom, Infinite Adventure ambassadors, footer) with a sticky header | `reference/00-site-preview-1..7.png` |
| 1 | Content > All entries | `reference/01-all-entries.png` |
| 2 | Entry editor: Northern Trail Outfitters home (opens from row 2 on page 1; the back arrow returns) | `reference/02-nto-home-entry.png` |
| 3 | Live Preview (opens from "Open Live Preview" on page 2; X closes it). Outlined elements show a solid outline and a fading "Edit" tag on hover | `reference/03-live-preview.png`, `reference/03-live-preview-hover.png` |
| 4 | Live Preview, "Corvara Launch Banner" sidebar (opens from the Edit tag on the hero headline; the back arrow returns to the entry fields) | `reference/04-hero-sidebar-1..3.png` |
| 5 | Video > Add content menu > "Add existing content" opens the Add existing entry window (Esc, X or clicking outside closes it) | `reference/05-add-content-menu.png`, `reference/05-add-existing-entry.png` |

## Status
- [x] Page 1: All entries
- [x] Logo + favicon (cropped from the source screenshot)
- [x] Page 2: Northern Trail Outfitters home entry
- [x] Page 3: Live Preview with hover-to-edit outlines
- [x] Page 4: Hero banner sidebar
- [x] Page 5: Add content menu + Add existing entry window
- [x] Selecting the Corvara Launch video: fills the Video field and fades the banner photo into the Corvara banner video (streamed from its hosted link)
- [x] Language menu: French (France) translates the preview site and sidebar labels
- [x] AI star on Heading > Translate: animated "Translating..." then "Découvrez la Corvara" with the How did AI do? bar (undo reverts)
- [x] Back to English restores the English heading (French translation is kept)
- [x] Mobile preview: the preview animates down to a 375px phone frame and the site switches to its mobile layout (Desktop button animates back)
- [ ] More pages
- [ ] Click path between pages and typed-in fields

## Presenting with the keyboard
Use → to advance through the demo in order and ← to step back. You can mix clicks and arrow keys.

1. Site preview, full screen (the starting page: no editor panel, no inspector outlines; scroll it with the mouse or trackpad)
2. Desktop icon: the editor panel slides in and you're in Live Preview
3. Edit tag on "Meet the Corvara"
4. Hero banner sidebar
5. Video > Add content menu
6. Add existing entry window
7. Corvara Launch video added (banner plays the video)
8. Language menu open
9. French (France)
10. AI star menu on Heading
11. Translate ("Translating..." then "Découvrez la Corvara")
12. Back to English
13. "..." menu next to Publish
14. Preview platforms (Web Preview, Mobile Preview, App Preview, Email Preview, Point of Sale Preview)
15. Mobile Preview (the site shrinks to a phone-width preview)
16. "..." menu
17. Preview platforms
18. App Preview (the mobile site inside an iPhone frame)
19. "..." menu
20. Preview platforms
21. Email Preview (the sidebar switches to the "My Newsletter" email entry; the preview shows the NTO win-back email with Desktop/Mobile tabs)
22. "..." menu
23. Preview platforms
24. Point of Sale Preview (NTO store app on a tablet, Retail Cloud style)

The third toolbar button (Responsive) in Live Preview goes back to the full-screen site preview.

→ on the last step resets everything and starts over.

## Hosting (Heroku)
The repo includes a tiny Node server with no dependencies (`server.js`, `package.json`, `Procfile`), so Heroku detects it as a Node.js app and serves `index.html` at the app's root URL. The page itself still works offline when you double-click `index.html`.

## Offline version
`offline/contentful-demo-offline.html` is the same demo with both videos (the Corvara banner and Outfitted for freedom) built into the file (about 24 MB). Double-click it to run it with no internet connection.
