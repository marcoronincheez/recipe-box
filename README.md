# Recipe box

A recipe app you install on your phone. Save recipes from links, Instagram posts and photos, sort them by type of dish, flag allergens, plan meals on a calendar and build a combined shopping list.

## How it works

- **No server:** it's a web app that Chrome installs like a normal app, with its own icon and window. It works offline.
- **Storage:** recipes, photos and lists are kept on your phone. Use **Settings → Download backup** now and then.
- **Reading recipes:** reading links and photos calls the Claude API with your own API key, which you enter in **Settings**. The key stays on your phone and is sent only to Anthropic.
- **Share to the app:** after installing, Recipe box appears in Android's share menu. Share a post from Instagram or a page from Chrome and it opens ready to read.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: layout, styles and code |
| `manifest.webmanifest` | App name, icon, colours and the share-menu entry |
| `sw.js` | Offline support (caches the app's own files) |
| `vendor/anthropic.js` | The official Anthropic JavaScript SDK (`@anthropic-ai/sdk` 1.22.0), bundled for the browser |
| `icons/` | App icons |

## Hosting

Any static host works. With GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.
