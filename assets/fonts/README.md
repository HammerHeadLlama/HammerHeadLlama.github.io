# Fonts

Self-hosted so the site makes no request to Google and looks the same everywhere, offline included.
All three families are under the SIL Open Font License 1.1 (full text and copyright lines in OFL.txt).

| Family | Files | Source |
|---|---|---|
| Archivo (variable: width 100–125%, weight 500–800) | archivo-500-800-*.woff2 | Google Fonts, Omnibus-Type/Archivo |
| IBM Plex Sans (variable 400–600, plus 400 italic) | ibm-plex-sans-*.woff2 | Google Fonts, IBM |
| IBM Plex Mono 400/500/600 | ibm-plex-mono-*.woff2 | Google Fonts, IBM |
| Noto Sans TC, site subset only | noto-sans-tc-var-subset.woff2 | Google Fonts `text=` subset |

Subsets kept: latin, latin-ext, greek (the science pages use Δ δ θ ρ) and symbols2 (arrows). The @font-face rules are at the top of assets/css/site.css.

The Noto Sans TC file holds only these 27 characters: 中人允台吋培學家庭才支收昱曾查浩生畫研科究育蘇計調高齊.
When copy adds a new Chinese character, rebuild it (DESIGN.md 2, Type): fetch
`https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500&display=swap&text=<every CJK character on the site>`
with a current Chrome user agent, download the woff2 it names and save it over noto-sans-tc-var-subset.woff2.
