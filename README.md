# Stano Bistro — web

Statický web pro **Stano Bistro & Coffee** (Litoměřická 272, Hoštka). Struktura převzata z webu Kitchen On Wheels, značka, texty, menu a fotky jsou ze stano-bistro.cz.

Zatím zůstávají původní nálepky (peel SVG v `assets/img/*_sticker.svg` a textové nálepky v hero/příběhu), změní se později. Sekce Recenze je skrytá, dokud nebudou skutečné recenze Stano Bistra.
Žádný build, čisté HTML + CSS + JS.

## Struktura

```
kitchen-on-wheels/
├── index.html
├── assets/
└── README.md
```

## Lokální spuštění

```bash
python -m http.server 5196 --directory kitchen-on-wheels
```

Pak otevřít http://localhost:5196 (v `.claude/launch.json` konfigurace `kitchen-on-wheels`).

## Nasazení

[Netlify Drop](https://app.netlify.com/drop) — přetáhnout celou složku `kitchen-on-wheels/`.
