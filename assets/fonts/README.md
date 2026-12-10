# Self-hosted web fonts

Latin-subset WOFF2 files copied from Google Fonts on 2026-12-10 so pages no longer wait on a render-blocking
fonts.googleapis.com stylesheet. All three families are licensed under the SIL Open Font License 1.1,
which allows self-hosting and redistribution.

- Saira Condensed 600/700/800/900 (Omnibus-Type)
- Public Sans variable 400-700 + italic 400 (USWDS)
- Space Mono 400/700 (Colophon Foundry)

@font-face rules live at the top of /styles.css. Preloads (Saira 800/900, Public Sans, Space Mono 400) are in each page's <head>.
