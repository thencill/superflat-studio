# Superflat Studio

A static, browser-only Minecraft Java Edition superflat preset builder.

## Run locally
Open `index.html` in a modern browser.

## Deploy to Cloudflare Pages
1. Put the contents of this folder in a GitHub repository.
2. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
3. Select the repository.
4. Framework preset: **None**.
5. Build command: leave blank.
6. Build output directory: `/` (or `.` if the UI requires a dot).
7. Deploy.

No server, database, environment variables, or build step are required.

## Exports
- Preset code: paste into Minecraft Java's Superflat **Presets** code field.
- Server JSON: a basic `generator-settings` style flat-generator object for server configuration. Review the exact server version's configuration format before using it.

Layer order in the editor is bottom to top. The generated preset format is `block-list;biome`.
