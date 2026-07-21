# Letter Petition — Article 32

A single-page site that helps someone fill in a Letter Petition to the
Supreme Court of India under Article 32, addressed to:

- **To:** pil-cell@sci.nic.in
- **Cc:** supremecourt@nic.in
- **Subject:** Letter Petition under Article 32 - Violation of Fundamental Rights (Articles 19 & 21)

## How it works

Everything runs in the browser — there's no backend and nothing is
transmitted anywhere while typing.

1. The visitor enters their name, address, and (optionally) an ID proof.
2. The letter builds itself live in a preview panel.
3. "Open in my email app" builds a `mailto:` link and hands off to the
   visitor's own email client so they review and send it themselves.
4. "Copy the letter" and "download as .txt" are there as a fallback for
   devices without a configured mail app.

## Running it

No build step — it's a single `index.html` with two Google Fonts
links. Open the file directly in a browser, or serve the folder with
any static file server.

## Hosting on GitHub Pages

1. Push this repo to GitHub.
2. Repo **Settings → Pages** → set source to the `main` branch, root folder.
3. It will be live at `https://<username>.github.io/<repo-name>/`.

## Disclaimer

Not affiliated with the Supreme Court of India or the National
Informatics Centre. It only assembles the letter text shown on screen
and opens the visitor's own email client — no server, no storage, no
data collection.
