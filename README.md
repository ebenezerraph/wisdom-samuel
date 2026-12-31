# Wisdom Samuel portfolio

## Run it on your computer
1. Install the LTS version of Node.js from nodejs.org.
2. Unzip this folder and open a terminal inside it.
3. `npm install`
4. `npm run dev`, then open the address it prints (usually http://localhost:4321).

To test on a phone on the same Wi-Fi: `npm run dev -- --host` and open the "Network" address.
Stop the server with Ctrl+C.

## Publish
Push to GitHub. In Cloudflare Pages choose framework "Astro", build command `npm run build`, output `dist`.

## Edit content
Sign in at app.pagescms.org, open the repository, then invite the artist by email.
