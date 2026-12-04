# Ritualist Records

Website source for https://ritualistrecords.com

## Open in Visual Studio Code
1. Extract this folder.
2. In VS Code, choose File → Open Folder and select `ritualist-records-vscode`.
3. Edit `public/index.html`.

## Cloudflare Worker deployment
This project is configured for the existing Worker named `ritualistrecords`.
The `wrangler.jsonc` file serves the contents of `public/` as static assets.

When connecting this repository to the existing Worker in Cloudflare:
- Build command: leave blank
- Deploy command: `npx wrangler deploy`
- Production branch: `main`
- Root directory: repository root

Cloudflare Workers Builds will deploy commits pushed to `main`.
