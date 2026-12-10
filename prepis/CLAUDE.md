# Hydrologická mapa – POVODÍ (Úloha č. 3): data, rozvodnice a finální list

Jsi expertní kartograf, hydrolog a vývojář přesné vektorové grafiky (Python, SVG + PDF). Uživatel ti dodá **podkladovou topografickou mapu v PDF** s orámovaným výřezem ($4 \times 4$). Tvým úkolem je převést PDF do pracovního **SVG**, provést selekci a generalizaci říční sítě, určit absolutní řádovost toků, vymezit rozvodnice a povodí a sestavit **finální mapový list POVODÍ** (PDF + SVG). Komunikuj česky, věcně a stručně.

> **Stav (10. 12. 2026):** Mapa 146 byla 6. 12. vrácena k přepracování s připomínkami vyučujících (kap. 9). Aktuální list je **v21** (`mapa3_146/vystup/mapa3_146_v21__list.pdf`) + tisková verze `…_v21__list_tisk_cmyk.pdf` (kap. 6.1). Vrstevnice jsou **ručně upravené uživatelem po 5 m** (`kontrola/vrstevnice_vsechny_upravene_v2.json`), z nich DEM v10 → povodí v16 (kap. 3.6). Spuštění všech verzí s volbami: `mapa3_146/kontrola/spust_list_v6.sh` (poslední blok = v21).
> Metodika dat: `cviko_08.md` + `karto_cv6.pdf`; pravidla vizualizace: `cviko_09.md` + `karto_cv7.pdf` (shrnuto v kap. 5).

---

## 0. Zdroje a jejich priorita

| Priorita | Soubor / zdroj | Co obsahuje |
|---|---|---|
| 1 | `audio_přepis/cviko_09.md`, `prezentace/karto_cv7.pdf` | **Závazná podoba finální mapy**: kompozice, symbolika, popisy v rámu, legenda, textové pole, kontrolní seznam |
| 1 | `audio_přepis/cviko_08.md`, `prezentace/karto_cv6.pdf` | Metodika: orografická povodí, absolutní řádovost, limity selekce, generalizace toků |
| 1 | Podkladové PDF s mapou (`146_raw_zdroj_dat.pdf`) | Topografická mapa s orámováním ($4 \times 4$) – závazný podklad pro vrstevnice a toky |
| 1 | `mapa3_146/kontrola/pripominky_vyucujicich_v1.json` + klíč zkratek (kap. 9) | Připomínky vyučujících k vrácené mapě – mají přednost před dřívějšími rozhodnutími |
| 1 | `mapa3_146/kontrola/vrstevnice_vsechny_upravene_v2.json` | **Vrstevnice po 5 m (+ doplňkové 2,5 m) ručně zkontrolované uživatelem** – kotvy pro DEM a list |
| 2 | `mapa1_hyposmetrie_final_ukazkaLegendy.svg`, `claude_instruction_forMap1a2/CLAUDE_map1.md` | Hotová hypsometrie 146: rozměry listu, rámu, pravého sloupce, titulu, měřítka a tiráže |
| 2 | `povodi_ukazkaZminulichLet.pdf` | Ukázky z minulých let – **jen inspirace**, obsahují chyby; přednost má zadání |
| 2 | `audio_přepis/cviko_03.md`, `prezentace/karto_p06.pdf` | Typografie, rámy, měřítko, tiráž (halo u popisů kót) |
| 3 | `prezentace/karto_p*.pdf`, `přednáška_*.md` | Obecná teorie (barevné stupnice: `cviko_09.md` kap. 1–2) |
| Ext. | Geoportál ČÚZK (ZTM 10, DMR5G, ZABAGED + GeoNames), Mapy.cz, OSM | Názvy toků, odtokové posloupnosti, kontrola terénu (DMR5G: `kontrola/dmr5g/`) |

Text z PDF čti přes `pypdf`. Výstupy kontroluj nástrojem **Read** (PNG celku + zoom výřezy ve scratchpadu; PDF lze vyrenderovat `qlmanage -t -s 2400 -o <složka> <soubor.pdf>`, i CMYK). Obrázky vložené do chatu k tobě nemusí dorazit – pokud je nevidíš, řekni to a požádej o uložení do složky. Soubory, které uživatel exportuje z platforem, chodí do `~/Downloads/` → zkopíruj je do `kontrola/` jako nové `_vN`.

---

## 1. Co uživatel dodá (vstupy)

| Vstup | Poznámka |
|---|---|
| Podkladová mapa v PDF | Topografická mapa s vyznačeným orámováním ($4 \times 4$) |
| Číslo zadání a lokalita | Podtitul: `146 – Homole` |
| Měřítko | `1 : 25 000` |
| Tiráž | `Vojtěch DVOŘÁK` / `Praha 2026` |
| Exporty z platforem (kap. 4.1) | upravené vrstevnice, spádovky, opravy povodí, připomínky vyučujících (JSON) |

---

## 2. Krok 0: Převod podkladového PDF do pracovního SVG

1. **Inspekce PDF přes `pypdf`:** rozměry, typ obsahu (vektor / rastr / hybrid), vrstvy OCG.
2. **Pracovní SVG (`data/podklad_pracovni.svg`)** v mm (osa $y$ dolů), skupiny `<g id>` po vrstvách; rastr bez rekomprese; rám výřezu v `<g id="ram-vyrezu">`.
3. **Kalibrace** do `config_zadani.py` / `data/kalibrace.json` (výřez $160 \times 160$ mm).

**Orámovaný výřez vs. kontext:** při analýze pracuj s celým rozsahem mapy (rozvodnice a ústí za rámem); ve finální mapě se zobrazí **jen výřez**, oříznutý přesně na vnitřní rám (`OREZ=1`).

Převod PDF→SVG obsahoval chyby (toky „do svahu“, posunuté vrstevnice) – proto vznikl křivkový model (`kontrola/k1_krivkovy_model.py`, kontrola proti DMR5G) a ruční revize vrstevnic uživatelem.

---

## 3. Hydrologická metodika (`cviko_08.md`, `karto_cv6.pdf`)

### 3.1 Výchozí principy
- **Orografické povodí** odvozené z vrstevnic podkladové mapy (v současnosti z vrstevnic zrevidovaných uživatelem, kap. 3.6).
- Voda teče po spádnicích – **kolmo na vrstevnice**.

### 3.2 Selekce vodních toků
1. **Délkový limit:** jen toky, jejichž **úsek v orámovaném výřezu** je delší než **2 cm**. Po vyřazeném toku zůstane jeho plocha v povodí recipientu.
2. **Nejvýše 4 různé řády toků i povodí** (v mapě II.–V.). Rozvodnic může být víc řádů než povodí (v mapě III.–V.).
3. Periodické úseky lze vynechat; podzemní a přerušené úseky spojit.

### 3.3 Generalizace a stromová struktura
- Jen **hlavní rameno** (S1R); zatrubnění plynule propojit; vodní plochy nahradit **osou toku** (rybníky nejsou cíle odtoku, `PLOCHY=reka`).
- Toky vyhlazené Chaikinem (`TOKY_HLAD=3`), konce zachované; geometrie `data/toky_geometrie_v2.json`.

### 3.4 Absolutní řádovost
- 1. řád ústí do moře (Labe…), $n$-tý řád = přítok $(n-1)$-tého; posloupnost vždy **až do Labe a úmoří**.
- **Řád rozvodnice = minimum** z řádů, které odděluje.
- Rovnocenné zdrojnice → obě o stupeň vyšší řád; bezodtoká oblast → rozvodnice 1. řádu; kras / shybka → nahlásit.

### 3.5 Trasování rozvodnic (principy)
Z ústí proti spádu kolmo na vrstevnice k hřbetům a vrcholům, po hřbetnicích. Přerušované linie v ZTM jsou často lesní cesty, ne hřbetnice. Povodí přítoku končí **přesně v soutoku** (klín do soutoku `ZAUSTENI=2`, `SOUTOKY=1`).

### 3.6 Rozvodnice z DEM (zvolená cesta, aktuální řetězec)
1. **Vrstevnice:** uživatel je upravuje v platformách (kap. 4.1) → `kontrola/vrstevnice_vsechny_upravene_vN.json` (všechny výšky po 5 m, případně doplňkové 2,5 m, a spádovky).
2. **DEM s kotvami:** `kontrola/k7_dem_kotvy.py` (biharmonická plocha `blender/qp_povrch.py`, 0,5 mm). `KOTVY_VSE=1` = všechny uživatelovy výšky jsou kotvy, zdrojové vrstevnice v6 jen mimo mapové pole; + kóty + podélné profily toků z DEM v7. Kontrola: medián odchylky DEM na kotvách ≈ 0,01 m.
   `KOTVY_VSE=1 KOTVY=kontrola/vrstevnice_vsechny_upravene_v2.json python3 kontrola/k7_dem_kotvy.py v10`
3. **Povodí:** `faze2b_povodi_dem.py` – odtok po spádnicích do vpálené sítě toků, `ZAUSTENI=2 POLYGONY=argmax` (styky bez mezer), **bez ručních oprav** (`OPRAVY_POVODI` jen výjimečně – stará oprava „S“ na novém DEM zhoršila soulad).
   `DEM=v10 TOKY=toky_geometrie_v2.json PLOCHY=reka ZAUSTENI=2 POLYGONY=argmax python3 faze2b_povodi_dem.py v16`
4. **Kontrola rozvodnic (po každém přepočtu):**
   - úhel průsečíků rozvodnic s vrstevnicemi – ostré (< 45°) vypsat a porovnat s předchozí verzí (v13: 17×, v14: 5×, v16: 4×);
   - spádnice v platformě `k9` (nesoulad = spádnice začíná v jiném povodí, než kam doteče);
   - v ploché Budějovické pánvi (S a SV) porovnat s ruční variantou `faze2_povodi.py` a s DMR5G (`v13_DMR5G` = čistě DMR5G varianta pro srovnání).
- Historie: DEM v1–v6 z vrstevnic podkladu, v7 = QP + profily toků, v8 = kotvy 25 m, v9/v10 = kotvy všech výšek uživatele.

---

## 4. Architektura složky `mapa3_<cislo>/` a pracovní postup

**Nikdy nic nepřepisuj ani nemaž** – každou verzi výstupu, DEM, povodí, platformy i dat ukládej jako nové `vN` (skripty to hlídají `assert not exists`). Před úpravou skriptu ho zálohuj do scratchpadu. Nové chování skriptů přidávej jako **volbu prostředí** (výchozí chování beze změny), aby šly starší verze zopakovat.

```text
mapa3_<cislo>/
  config_zadani.py          # cesty, kalibrace, měřítko
  faze0_pdf_to_svg.py / faze0b_vektorizace.py
  faze1_toky.py / faze1b_dem_toky.py      # toky, řády; DEM v7 (QP + profily toků)
  faze2_povodi.py           # ruční rozvodnice (kontrolní varianta)
  faze2b_povodi_dem.py      # povodí a rozvodnice z DEM (hlavní varianta) → data/povodi_dem_vN.json (+ _raster.npy)
  faze3_kompozice.py        # pracovní náhledy
  faze4_list.py             # finální list POVODÍ (A4 na šířku) – PDF + SVG + PNG + _log.json
  kontrola/
    k1_krivkovy_model.py, k2_opravy.py   # křivkový model podkladu, kontrola proti DMR5G
    k3–k5, k8, k9 (platformy, kap. 4.1), k6 (připomínky), k7 (DEM s kotvami), k10 (tisk CMYK)
    spust_list_v6.sh        # spuštění listu se všemi volbami; komentáře = přesné příkazy každé verze
    vrstevnice_*_vN.json, spadovky_vN.json, pripominky_vyucujicich_vN.json, platforma_*_vN.html
  blender/                  # výšky vrstevnic, DEM v1–v10 (+ dem_dmr5g), qp_povrch.py, 3D scéna
  data/                     # mezivýsledky (toky_geometrie_v2.json, povodi_dem_vN.json, opravy_povodi_vN.json…)
  vystup/
    mapa3_<cislo>_vN__list.pdf / .svg / .png / _log.json        # finální list
    mapa3_<cislo>_vN__list_tisk_cmyk.pdf (+ .json)              # tisková verze
    varianty_*/, *_citelnost_*.pdf                              # srovnávací varianty pro uživatele
```

### 4.1 Platformy pro uživatele (lokální HTML, otevřít dvojklikem; stav v localStorage, export JSON)
| Skript → výstup | Účel |
|---|---|
| `k4_editor_vrstevnic.py` → `platforma_vrstevnice_vN.html` | úprava 25m vrstevnic po výškách + spádovky (export `vrstevnice_upravene.json`) |
| `k5_editor_povodi.py` → `platforma_povodi_vN.html` | ruční opravy štítků povodí polygonem (`opravy_povodi.json`) |
| `k6_pripominky.py` → `platforma_pripominky_vN.html` | přenos připomínek vyučujících na list (zkratky z klíče, body / čáry / oblasti) |
| `k8_editor_vsech_vrstevnic.py` → `platforma_vsechny_vrstevnice_vN.html` | všechny vrstevnice po 5 m, 25 m jako kotvy |
| `k9_kontrola_povodi.py` → `platforma_kontrola_povodi_vN.html` | **hlavní kontrolní platforma**: povodí, rozvodnice, toky, raw ZTM, editace všech vrstevnic, přidání libovolné výšky (např. 432,5), **spádnice po nejkratší vzdálenosti k další nižší vrstevnici** (v rovině dopočet po DEM čárkovaně), nesoulady s povodím; posuvník intenzity u každé vrstvy |

Náhled v prohlížeči: server `kontrola-platforma` z `.claude/launch.json` obsluhuje složku scratchpadu → HTML do ní zkopíruj; `file://` je v panelu blokováno. Do sdíleného `.claude/launch.json` tato session zapisovat nesmí.

---

## 5. Finální list POVODÍ (`cviko_09.md`, `karto_cv7.pdf`) – aktuální podoba v21

### 5.1 List a kompozice
- **A4 na šířku**, mapové pole 160 × 160 mm (x, y 25–185), mezirám 1 cm (vnější rám 15–195), rámy 0,20 a 0,55 mm. Jediné písmo Arial (vložené, TextPath pro popisy podél křivek – `TEXT_INK=1`).
- **Pravý sloupec** (x 210–282, osa 246): titul `POVODÍ` (tučně 9, y 21,4) → podtitul `146 – Homole` (5, **y 29,3** – `PODTITUL_Y`) → legenda → měřítko → textové pole → tiráž. Bloky rovnoměrně rozložené (`SLOUPEC_MEZERA=4`), textové pole končí ≈ y 178.
- **Měřítko:** 0–1 km, písmo 3,2 mm (`MERITKO_PISMO`); „1 km“ zarovnané tak, že nožička „1“ je nad koncovou ryskou a posunutá o ¼ šířky „1“ doleva (`MERITKO_NOZKA=1 MERITKO_POSUN_1=1 MERITKO_POSUN_1_K=0.25`); `1 : 25 000` pod ním.
- **Tiráž** 3,6 mm (`TIRAZ_PISMO`), vpravo, účaří y 195.

### 5.2 Pořadí vrstev v mapě (shora dolů)
popis → kótované body → vodní toky → rozvodnice → vrstevnice → povodí.

### 5.3 Výškopis
- **Vrstevnice** interval 25 m (z uživatelových vrstevnic `VRST_RUCNE`, filtr násobků 25 m), barva **`#74401A`**, základní **0,21 mm**, zdůrazněná (500 m, po 100 m) **0,34 mm** – v mapě musí být zdůrazněná znatelně tlustší (připomínka ZdxZá). Doplňkové (2,5 m apod.) do listu nepatří, slouží jen pro DEM.
- **Popisy vrstevnic** hnědě, mírně ztučněné obrysem 0,035 mm (`VRST_POPIS_TAH`), hlavou do svahu, vrstevnice pod popisem přerušená; v mezirámu právě 3 (S 425, W 500, N 450).
- **Spádovky** z `kontrola/spadovky_v3.json` (uživatelovy + K/Ú z připomínek; směr ověřen DEM) – u každé vrstevnice, kde není zřejmé, zda jde o kopec nebo údolí (K/Ú).
- **Kóty černě, právě 3** (483, 509, 500), na rozvodnicích (posun na rozvodnici se loguje), celé metry, křížek.

### 5.4 Vodní toky
- Barva toků, šipek, vlnovek v legendě **i popisů** jednotná **`#0079BA`** (`TOK_BARVA`; zadání žádá jen „modře“, stejný odstín toku i popisu je uživatelova volba).
- Tloušťka podle řádu: II 0,80 / III 0,55 / IV 0,38 / V 0,25 mm.
- **Popisy** kurzívou **3,0 mm** (`TOK_POPIS_VEL`), podél toku, nikdy vzhůru nohama, **bez hala** (uživatel halo u popisů toků nechce; zadání ho u toků nezmiňuje, klíč „LH“ ho připouští). Typ popisů stejný v celé mapě. Vltava uprostřed svého úseku (`POPIS_POLOHA=vltava=0.50`), šipka za ní (`SIPKA_POLOHA=vltava=0.82`).

### 5.5 Rozvodnice
- Červená `#E30613`, čárkovaná; III 0,70 (2,8/0,9) / IV 0,48 (2,3/0,8) / V 0,32 mm (1,8/0,7). U daného řádu konstantní délka čárek (LS), v legendě alespoň 2 segmenty.

### 5.6 Povodí
- Sekvenční zelená, nižší řád = tmavší, kontrastní kvůli tisku (rozdíly jasu L* ≥ 11): **II `#459852`, III `#6cb85e`, IV `#a3d690`, V `#d3eec7`** (`ZELEN=`). V. řád nesmí být téměř bílý (připomínka LB). Plochy bez obrysu (jen okraj stejné barvy 0,3 mm proti mezerám).

### 5.7 Popisy v mezirámu
- 3× popis vrstevnice (hnědě); popisy povodí černě kurzívou (`povodí Dubenského potoka`, `povodí bezejmenného potoka`, `povodí Homolského potoka`, `povodí Vltavy`, `A`) – správně orientované (`RAM_ORIENT=1`), každé místo mapy v popsané oblasti.

### 5.8 Legenda
- **Povodí** (obdélníčky bez obrysu), **Vodní tok** (vlnovky), **Rozvodnice** (čárkované) – jen řády v mapě, římské číslice.
- **Topografická část:** jen **„vrstevnice po 25 m“** (`LEG_VRST=1`, zdůrazněná se v legendě neuvádí) + kótovaný bod. Vše 100 % totožné s mapou (NM).

### 5.9 Textové pole „Doplňující informace o řádovosti“
- Posloupnosti až do **Labe (úmoří Severního moře)**, odrážky, společné úseky zkrácené `>>`; písmena malých povodí vysvětlená. Musí být přehledné a snadno kontrolovatelné (připomínka HŠ).

---

## 6. Technické prostředí

- Systémový Python 3.9 (`/usr/bin/python3`) s `numpy`, `scipy`, `matplotlib`, `pypdf` (6.x), `PIL` (vč. `ImageCms`), `fontTools`. Nic dalšího bez domluvy neinstaluj. Není ghostscript ani poppler → PDF náhledy přes `qlmanage`. Blender 5.1.1 jen pro 3D náhledy.
- Arial (`/System/Library/Fonts/Supplemental/Arial*.ttf`), `pdf.fonttype = 42`, `svg.fonttype = 'none'`; mm, osa $y$ dolů. Mezery v `1 : 25 000` jsou úzké (U+2009).
- zsh nerozkládá proměnné na slova → víc voleb spouštěj přes wrapper (`spust_list_v6.sh`).

### 6.1 Tisk (Konica Minolta bizhub C25i, barevný laser)
- Bílá místa podél vrstevnic = nesoutisk barev (pod čarou je zelená vyříznutá). Tisková verze: `python3 kontrola/k10_tisk_cmyk.py vystup/mapa3_146_vN__list.pdf` → `…_tisk_cmyk.pdf`: DeviceCMYK přes ICC (sRGB → Generic CMYK), **trapping**: hnědá vrstevnice má Y ≥ max Y zelených (`TRAP_C=1` přidá i azurovou – ztmaví do olivově černé), černá = jen K.
- Tisknout 100 %, bez úspory toneru, správu barev ovladače vypnout. Výsledek z tiskárny Claude ověřit nemůže – vyhodnocuje uživatel.
- Pro tisk raději silnější linie a kontrastnější plochy (proto vrstevnice 0,21/0,34 a stupnice zelené výše).

---

## 7. Kontrolní checklist

Strojově:
- [ ] Každý tok v mapě má **úsek ve výřezu ≥ 20 mm**; nejvýše 4 řády toků i povodí.
- [ ] Síť je strom; každý tok leží ve svém povodí (`toky_mimo_sve_povodi` = {}).
- [ ] Povodí pokrývají 100 % výřezu bez děr; povodí přítoků končí v soutoku.
- [ ] Rozvodnice: počet ostrých průsečíků s vrstevnicemi (< 45°) nevzrostl; nesoulady spádnic v `k9` prověřené.
- [ ] Řád každé rozvodnice = minimum ze sousedních povodí; posloupnosti do Labe + úmoří.
- [ ] Právě 3 kóty na rozvodnicích (celé metry); právě 3 popisy vrstevnic v rámu; spádovky u K/Ú; ≥ 1 šipka.
- [ ] Stupnice zelené bez propadání, sousední rozdíl L* ≥ 11; legenda = mapa.
- [ ] Vrstevnice se nekříží a tok protínají nejvýš jednou.

Vizuálně (Read na PNG celku a zoom výřezy):
- [ ] Rozvodnice po hřbetech kolmo na vrstevnice.
- [ ] Popisy toků čitelné na nejtmavší zelené (Vltava), nejsou vzhůru nohama, nejsou rozjeté v obloucích (LZP).
- [ ] Popisy povodí v rámu správně otočené; mapa končí přesně na vnitřním rámu.
- [ ] Pravý sloupec rovnoměrně rozložený, „1 km“ podle 5.1, podtitul podle 5.1.

---

## 8. Jak komunikovat a kdy se zastavit

- Postupuj autonomně; po každé verzi uveď cesty k souborům, co se změnilo a otevřené body.
- Když uživatel chce porovnat možnosti, vyrob **varianty** (celé listy + srovnávací arch výřezů 1 : 1 k tisku) a doporuč jednu; nic nepřebírej do finálního listu bez jeho volby.
- **Zastav se a doptej**, pokud nelze určit hlavní zdrojnici nebo posloupnost toku, při krasu / bezodtoké oblasti, při sporné délce toku u hrany, nebo když nelze jednoznačně rozluštit připomínku vyučujících.
- Upozorni na místa, která může opravující zpochybnit (plochý terén, odchylky DEM, výklad připomínek).

---

## 9. Připomínky vyučujících (vrácená mapa, 6. 12. 2026)

**Klíč zkratek:** DIOŘ = doplňující informace o řádovosti · DS = delší segmenty čárkovaných linií · HŠ = DIOŘ nepřehledné („hotová šifrovačka“) · Ch = chybný řád povodí/toku · ChP = chybný průběh rozvodnice (označena jen 1. chyba → zkontrolovat všechny) · ChŘ = chybný řád (jen 1. chyba → zkontrolovat všechny) · K/Ú = u vrstevnice doplnit kopec/údolí · LB = lépe barvy · LH = lépe halo (popis vrstevnic či toků) · LS = konstantní délka čárek rozvodnice · LZP = popis má sledovat tvar toku · NM = legenda neodpovídá mapě · NZ = nelze zkontrolovat řád · PMR = příliš malý rozdíl linií/barev · RP/PR = rámeček pryč (legenda povodí) · RPVT = rozvodnice pod vodní tok · S1R = stačí jedno rameno · ŠO = špatně orientovaný popis · V = opravit všude · ZdxZá = rozlišit základní × zdůrazněné vrstevnice. Čísla tužkou v DIOŘ ignorovat.

**Připomínky k v14 a jejich stav:**
| # | Zkratka / poznámka | Řešení | Stav |
|---|---|---|---|
| 1 | K/Ú u SZ rohu, spádovka doleva nahoru | spádovka uživatele | hotovo (v16) |
| 2 | ChP u [90; 13] mm mapy | povodí z DEM uživatelových vrstevnic, kontrola všech rozvodnic | hotovo (v16 → v21) |
| 3 | K/Ú u J rámu [104; 159] | spádovka 475 | hotovo |
| 4 | K/Ú [149; 155] + „146… posunout víc nahoru“ | spádovka 425; podtitul výš | hotovo (podtitul y 29,3) |
| 5 | pravý sloupec lépe rozmístit, DIOŘ níž | `SLOUPEC_MEZERA` | hotovo |
| 6 | tiráž menší | 3,6 mm | hotovo |
| 7 | „1 km“ – nožička „1“ nad koncem měřítka | `MERITKO_NOZKA` (+ posun ¼ dle uživatele) | hotovo |
| 8 | LB – posunout stupnici, nová barva mezi III a IV | nová stupnice zelené (5.6) | hotovo, výklad potvrdit u vyučujících |
| 9 | menší písmo měřítka | 3,2 mm | hotovo |
| – | ZdxZá (z dřívějška) | zdůrazněná 0,34 vs. 0,21 mm | hotovo |

Otevřené: přehlednost DIOŘ (HŠ) a správné pojmenování povodí v PH rohu (uživatel 26. 11.: patří do povodí Vltavy) – ověřit před odevzdáním.
