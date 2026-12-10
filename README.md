# Povodí s AI · Homole

Doprovodný web ke 3. semestrální mapě z předmětu Kartografie (PřF UK): **POVODÍ, 146 – Homole**. Mapu vytvořil agent Claude Code (model Opus 5.5) ve spolupráci se mnou, odevzdaná verze v21 vznikla po připomínkách vyučujících.

Další mapy: [Hypsometrie s AI](https://dvoravojt-arch.github.io/Hypsometrie/)

## Co na webu je

- interaktivní 3D terén z výškového modelu (DEM v10) s barvami povodí, po kterém jde pustit déšť,
- mapa v21 rozložená na vrstvy (povodí, rozvodnice, toky, vrstevnice, kóty) s informacemi o povodí,
- vrácená verze v14 s připomínkami vyučujících a jejich řešením, porovnání v14 × v21,
- všech 21 verzí mapového listu,
- video simulace odtoku z Blenderu,
- živá kontrolní platforma `platforma/kontrola_povodi.html`,
- přepis promptů a odpovědí AI a `CLAUDE.md`.

## Obsah repozitáře

| Cesta | Co to je |
|---|---|
| `index.html` | celý web, jeden soubor bez sestavování (three.js se načítá z CDN) |
| `teren/` | výšky (`vyska.u16`, h = 390 + u16/100 m), povodí na mřížce (`povodi.u8`), textura a `info.json` |
| `mapy/nahledy/` | náhledy verzí v1–v21 a varianta v13 jen z DMR5G |
| `mapy/` | odevzdaná v21 (PDF, SVG, tisková CMYK verze) a vrácená v14 |
| `video/` | animace odtoku z Blenderu a rendery |
| `data/` | popisky verzí a připomínky vyučujících |
| `platforma/` | kontrolní platforma povodí (samostatné HTML) |
| `prepis/` | přepis promptů a odpovědí, úplný přepis s nástroji, `CLAUDE.md` |

## Zveřejnění přes GitHub Pages

1. Nahraj obsah této složky do kořene nového repozitáře, větev `main`. Nezapomeň na skrytý soubor `.nojekyll`.
2. V repozitáři otevři **Settings → Pages**.
3. U **Build and deployment** zvol **Deploy from a branch**, větev `main` a složku `/ (root)`, a ulož.
4. Za minutu až dvě poběží web na `https://<uživatel>.github.io/<repozitář>/`.

Web potřebuje běžet ze serveru (GitHub Pages, nebo `python3 -m http.server` ve složce). Otevřený dvojklikem jako soubor nenačte 3D terén ani vrstvy mapy.

---

Vojtěch Dvořák · Praha 2026
