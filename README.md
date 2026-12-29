# Contentful Offline Demo

A self-contained, offline click-through demo of the Contentful web app, rebuilt as real HTML/CSS (text stays text, the layout is responsive).

## Run it
Double-click `index.html`. You don't need a server, internet connection or login.

## Pages
| # | Page | Source screenshot |
|---|------|-------------------|
| 1 | Content > All entries | `reference/01-all-entries.png` |

## Status
- [x] Page 1: All entries
- [ ] Official logo (drop the logo file in and embed it in the top-left logo slot)
- [ ] More pages
- [ ] Click path between pages and typed-in fields

## Hosting (Heroku)
The repo includes a tiny Node server with no dependencies (`server.js`, `package.json`, `Procfile`), so Heroku detects it as a Node.js app and serves `index.html` at the app's root URL. The page itself still works offline when you double-click `index.html`.
