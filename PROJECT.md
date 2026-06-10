# PROJECT.md

## 1. Project purpose

Tento soubor slouží jako průběžný projektový deník a governance dokument pro obsahovou bázi workshopu k zákonu č. 330/2025 Sb. o správě informací o stavbě a vystavěném prostředí.

Účelem obsahové báze je připravit praktický, manažersky srozumitelný workshop pro veřejné zadavatele, modelově zejména kraje a jejich organizace. Workshop má vysvětlit požadavky zákona, ověřit připravenost organizace a připravit podklady pro prezentaci, checklist, webovou znalostní bázi a exporty.

## 2. Authoritative brief

Hlavní a závazné zadání projektu je `00_ZADANI_A_STRUKTURA_WORKSHOPU.md`.

Při další práci má být tento soubor čten jako první spolu s `PROJECT.md`. Zdrojové podklady ve složce `Podklady/` se používají jako podklad, ale bez výslovného zadání se nemění.

## 3. Key decisions already made

- Primárním zdrojem pravdy je Markdown, nikoliv PowerPoint.
- PowerPoint je exportní a výstupní formát.
- První verze je obecná, ale modelovaná hlavně na krajích a veřejných zadavatelích.
- Workshop je praktický a manažerský, nikoliv detailní právní seminář nebo technické školení software.
- Bloky 0–4 vysvětlují zákon a jeho požadavky (moduly `01_`–`05_` v `A_vysvetleni/`).
- Blok 2 = pojmy a co zákon požaduje; blok 3 = povinné osoby a dotčené stavby.
- Blok 5 je diagnostika připravenosti (moduly `07_`–`16_` v `B_diagnostika/`).
- Typ modulu určuje složka; pořadí = prefix souboru; mapování v `01_obsah/INDEX.md`.
- Účinnost: kontext v části A, referenční příloha `reference/casova-os-a-ucinnost-referencni.md`, zopakování v `18_` — ne samostatný workshopový blok.
- Blok 6 je generická roadmapa do roku 2027.
- Blok 7 je závěr a navazující kroky.
- Témata CDE a technologií jsou zahrnuta pod připraveností, nikoliv jako samostatná softwarová demonstrace.
- Smlouvy, veřejné zakázky, FIDIC, role správce stavby / engineer a CDE jsou chápány jako jeden propojený systém kontroly projektu.
- Diagnostika připravenosti se týká organizace jako celku, nejen jednoho projektu.

## 4. Work log

### 2026-06-10 - Sprint 12: snímky prezentace ve všech modulech

**Vytvořeno nebo aktualizováno**

- `A_vysvetleni/02_zakladni-pojmy-ims-dims-dss-cde-kontejner.md` — `## 11. Snímky prezentace`, 6 snímků (Co zákon požaduje, IMS, CDE, DSS, kontejner, souhrn pojmů); přejmenováno ze `Slide verze`.
- `A_vysvetleni/03_povinne-osoby.md` — `## 11. Snímky prezentace`, 3 snímky (dvě otázky, kdo je povinná osoba, podmínky § 4); přejmenováno.
- `A_vysvetleni/04_dotcene-stavby-vyjimky-prechodna-ustanoveni.md` — doplněn `## 3. Jednoduché vysvětlení` (§ 4 odst. 1, § 5, § 18) a `## 10. Poznámky pro řečníka`; `## 11. Snímky prezentace`, 4 snímky (podmínky, přechodný režim, tři skupiny, souhrn); přejmenováno.
- `A_vysvetleni/05_zivotni-cyklus-a-informacni-milniky.md` — `## 11. Snímky prezentace`, 4 snímky (průběžné informace, 5 milníků, milník b + zadávání, přechodný režim a termíny); přejmenováno.
- `B_diagnostika/07_pripravenost-organizace-uvod.md` — `## 11. Snímky prezentace`, 2 snímky (přechod z výkladu, metodika 8 oblastí); doplněno z prázdné sekce.
- `B_diagnostika/08` až `B_diagnostika/15` — `## 12. Snímky prezentace`, 2 snímky na oblast (Snímek 1: úvod oblasti, kontrolní otázka; Snímek 2: příklad z praxe ze §4); přejmenováno ze `Slide verze`.
- `B_diagnostika/16_shrnuti-diagnostiky.md` — `## 11. Snímky prezentace`, 3 snímky (profil semaforem, priority + vlastník, profil není audit); doplněno z prázdné sekce.
- `C_akce_a_zaver/17_roadmapa-do-roku-2027.md` — `## 8. Snímky prezentace`, 3 snímky (6 fází roadmapy, priority z diagnostiky, volitelný snímek podpora); přejmenováno.
- `C_akce_a_zaver/18_zaver-a-navazujici-kroky.md` — `## 8. Snímky prezentace`, 2 snímky (co jsme prošli + termíny, 3 kroky do 90 dnů); přejmenováno.
- `02_slides/workshop-obecny-kraje.md` — plná tabulka dramaturgie snímků pro bloky 0–7 (pořadí, titulek, zdroj, čas, povinný/volitelný); aktualizovány stavy bloků.

**Nezměněno**

- Složka `Podklady/`.
- Obsah `## 1`–`## 10` (nebo `## 11`) modulů části A a B (výjimka: modul 04 — doplněn §3 a §10 jako opravné riziko).
- `00_ZADANI_A_STRUKTURA_WORKSHOPU.md`.
- Šablony a `01_obsah/INDEX.md`.
- Finální PPTX, webové texty, checklist (beze změn).

**Předpoklady**

- Snímky jsou odvozeny z existujícího obsahu modulů (§1, §3, §6, §9); žádné nové právní povinnosti nevymyšleny.
- Modul 04 §3: obsah doplněn jako pracovní výklad § 4 odst. 1, § 5, § 18 zákona; označen jako interpretace tam, kde je to vhodné.
- Diagnostické snímky neobsahují semafor na slidu — semafor zůstává v §10 modulu a v diskusi.
- Celkový počet snímků: 47 (verze 3 h) nebo cca 38 (verze 2 h bez volitelných).

**Otevřené otázky**

- Právní revize obsahu §3 v modulu 04 (doplněno jako interpretace, doporučena lidská kontrola).
- §13 Detail pro web u diagnostických modulů 08–15 stále TODO.
- Příklady Controlis v §4 modulů 08–15 stále TODO.
- Finální PPTX export; grafický design (04_assets/).

**Doporučený další sprint**

- Obsahová revize modulu 04 — ověřit přesnost výkladu § 4 odst. 1 a § 5 oproti zákonovému MD.
- Doplnit §13 Detail pro web u modulů 08–15.
- Doplnit příklady Controlis do §4.
- Po grafické přípravě: export do PPTX (06_export/).

### 2026-06-09 - Sprint 11: příklady z praxe v diagnostických modulech

**Vytvořeno nebo aktualizováno**

- `templates/template_modul_diagnosticky.md` — nová `## 4. Příklad z praxe`, přečíslování §5–§13.
- `AGENTS.md` — pravidla pro příklady z praxe v modulech `08`–`15`.
- `B_diagnostika/08`–`15` — doplněna §4 (typická situace, lepší stav, otázka, zdroj + TODO Controlis), přečíslování sekcí, §12 Slide verze s textem příkladu.
- `B_diagnostika/07_pripravenost-organizace-uvod.md` — odkaz na §4 v modulech `08`–`15`.
- `01_obsah/INDEX.md` — poznámka k §4 a §12 u diagnostiky.
- `04_assets/exports/pdf_katalog_bim_mapovani.md` — mapování na všechny moduly `08`–`15`.
- `04_assets/exports/pdf_zaklady_spravy_informaci_extract.txt`, `pdf_cde_principy_extract.txt`, `pdf_smluvni_prilohy_extract.txt` — extrakce z PDF podkladů.
- `03_checklist/checklist-pripravenosti.md` — příklady důkazů připravenosti v poznámkách.
- `02_slides/workshop-obecny-kraje.md` — odkaz na §12 slide příkladu.

**Nezměněno**

- Složka `Podklady/`.
- Moduly části A, `16_shrnuti-diagnostiky`, `17`–`18`.
- `00_ZADANI_A_STRUKTURA_WORKSHOPU.md`.
- Finální PPTX, web §13 Detail pro web, interní příklady Controlis (zůstávají jako TODO v §4).

**Předpoklady**

- Příklady jsou interpretace / ilustrace z podkladů, ne právní povinnost.
- Univerzální formulace pro veřejné zadavatele; bez reálných názvů klientů.
- TODO Controlis v každém modulu `08`–`15` pro budoucí doplnění.

**Otevřené otázky**

- Doplnit interní příklady Controlis do §4 modulů.
- §13 Detail pro web u diagnostických modulů.
- Beze změny: revize modulu `04`, FIDIC, forma checklistu.

**Doporučený další sprint**

- Obsahová revize `A_vysvetleni/04_dotcene-stavby-vyjimky-prechodna-ustanoveni.md`.
- Doplnit §13 Detail pro web u diagnostických modulů; doplnit příklady Controlis tam, kde budou k dispozici.
- Synchronizovat finální slide outline bloku 5 (včetně příkladů) do exportu.

### 2026-06-09 - Sprint 9: synchronizace podpůrné dokumentace

**Vytvořeno nebo aktualizováno**

- `README.md` — přepsán stav projektu (červen 2026), tabulka rozpracování, aktuální struktura repozitáře a priority.
- `01_obsah/INDEX.md` — sjednoceny stavy modulů `02` a `03` na `draft`; opravena cesta k modulu 13 (`spravce-stavby` bez FIDIC v názvu souboru); doplněny poznámky o §10–§12 a PDF mapování.
- `03_checklist/checklist-pripravenosti.md` — opravena cesta k modulu 13; upřesněn popis (pracovní draft, ne skeleton).
- `AGENTS.md` — doplněny složky `04_assets/exports/` a `Podklady/`.
- `02_slides/workshop-obecny-kraje.md` a `05_web/struktura-webu.md` — upřesněn stav rozpracování diagnostických modulů.

**Nezměněno**

- Obsah modulů v `01_obsah/`.
- Složka `Podklady/`.
- `00_ZADANI_A_STRUKTURA_WORKSHOPU.md` (závazné zadání beze změny).
- Finální exporty a webové texty.

**Předpoklady**

- Autoritativní moduly jsou pouze v podsložkách `A_vysvetleni/`, `B_diagnostika/`, `C_akce_a_zaver/` a `reference/`.
- Soubor modulu 13 se jmenuje `13_smlouvy-zadavani-spravce-stavby.md`; FIDIC je vynechán v základní verzi obsahu.

**Otevřené otázky**

- Beze změny oproti Sprintu 8.

**Doporučený další sprint**

- Obsahová revize `A_vysvetleni/04_dotcene-stavby-vyjimky-prechodna-ustanoveni.md`.
- Doplnit §10–§12 u modulů `B_diagnostika/07`–`16` a synchronizovat slides.

### 2026-06-09 - Sprint 8: doplnění diagnostických modulů 09–15

**Vytvořeno nebo aktualizováno**

- `B_diagnostika/09_role-a-odpovednosti.md` až `15_kapacity-vzdelavani-a-rizeni-implementace.md` — doplněno jádro §3–§10 podle vzoru modulu 08, s právní oporou, semaforem a poznámkami pro řečníka.
- `B_diagnostika/13_smlouvy-zadavani-spravce-stavby.md` — title změněn na „Smlouvy a zadávací dokumentace“; FIDIC vynechán (rozšíření v další verzi).
- `B_diagnostika/16_shrnuti-diagnostiky.md` — pracovní tabulka profilu v §9.
- `04_assets/exports/pdf_katalog_bim_extract.txt` a `pdf_katalog_bim_mapovani.md` — extrakce a mapování PDF katalogu BIM pro moduly 10, 12, 13.
- `03_checklist/checklist-pripravenosti.md` — semaforová kritéria ze modulů 09–15.
- `01_obsah/INDEX.md` — popis modulu 13.

**Nezměněno**

- Složka `Podklady/`.
- §11 Slide verze a §12 Detail pro web u diagnostických modulů.
- Moduly části A (kromě existujících odkazů z diagnostiky).
- Finální PowerPoint, webové texty a exporty.

**Předpoklady**

- PDF katalog BIM použit jako interpretace / doporučení, ne jako právní povinnost.
- Organizační požadavky (role, plán, metodiky) označeny jako interpretace tam, kde zákon přímo neurčuje RACI.
- Vyhlášky podle § 17 ve vývoji — v modulu 10–12 explicitně uvedena nejistota detailu.

**Otevřené otázky**

- Lidská revize právních odkazů na odstavce/písmena v doplněných modulech.
- Zda v další verzi rozšířit modul 13 o FIDIC a roli správce stavby.

**Doporučený další sprint**

- Obsahová revize `A_vysvetleni/04_dotcene-stavby-vyjimky-prechodna-ustanoveni.md`.
- §11–§12 u modulů B_diagnostika a synchronizace slides.

### 2026-06-09 - Sprint 7: obsahová revize modulů 02, 03 a 05 (část A)

**Vytvořeno nebo aktualizováno**

- `A_vysvetleni/02_zakladni-pojmy-ims-dims-dss-cde-kontejner.md` — přestavěn z abecedního slovníčku na model co → jak → z čeho → kdy (min.) → pojmy jako nástroje; kotvení v § 4 odst. 2 a § 9; doplněn § 4 do `legal_refs`; slide body; status `draft`.
- `A_vysvetleni/03_povinne-osoby.md` — nový rámec „Teď víme, co zákon požaduje — jsme povinná osoba?“; odkaz na 02; odstraněna stará dramaturgie; mosty na 04 a 08; slide body; status `draft`.
- `A_vysvetleni/05_zivotni-cyklus-a-informacni-milniky.md` — doplněn kompletní výklad § 7 odst. 2 písm. a)–e), odst. 3–5, praktické dopady, poznámky pro řečníka a slide body; návaznost na 02.

**Nezměněno**

- Složka `Podklady/`.
- Modul `04_dotcene-stavby-vyjimky-prechodna-ustanoveni.md`, diagnostické moduly, `INDEX.md`, slides, šablony governance.

**Předpoklady**

- § 7 v modulu 02 jen jednou větou bez výčtu milníků; detail v modulu 05.
- Obsah kontejnerů doplní prováděcí předpis (§ 7 odst. 5) — v modulu 05 označena nejistota.

**Doporučený další sprint**

- Obsahová revize modulu `04_dotcene-stavby-vyjimky-prechodna-ustanoveni.md`.
- Doplnit diagnostické moduly `09`–`15`.
- Volitelně rozšířit detail modulu 02 (příklady pro kraje, sekce web).

### 2026-06-09 - Sprint 6: restrukturalizace modulů a governance

**Vytvořeno nebo aktualizováno**

- `01_obsah/reference/casova-os-a-ucinnost-referencni.md` — přesun z `A_vysvetleni/06_`.
- Zjednodušen frontmatter všech modulů: odstraněno `module_id`, `module_type`, `workshop_part`, `workshop_block`.
- Přepsán `01_obsah/INDEX.md` — nové pořadí bloků 2/3, cesty k souborům, sekce reference.
- Aktualizovány šablony, `AGENTS.md`, slides, web, checklist, `README.md`, `00_ZADANI` §8–9 a bloky 2/3.
- Wikilinky na časovou osu sjednoceny na `casova-os-a-ucinnost-referencni`.

**Nezměněno**

- Obsah modulů `02_zakladni-pojmy` a `03_povinne-osoby` (textová revize až v dalším sprintu).
- Složka `Podklady/`.

**Předpoklady**

- Prefix `01_`–`18_` a složka určují typ a pořadí; workshopové bloky jsou v INDEX a slides.

**Doporučený další sprint**

- Obsahová revize `02_zakladni-pojmy` (co/jak/kdy + pojmy jako nástroje) a `03_povinne-osoby` (úvod „jste to vy?“).
- Doplnit skeleton modulů `04_`, `05_` a diagnostiky `09`–`15`.

### 2026-06-09 - Sprint 5: termíny platnosti a účinnosti (část první)

**Vytvořeno nebo aktualizováno**

- `Podklady/Zákon o správě informací…md` — doplněn [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 34|§ 34]] podle PDF.
- `A_vysvetleni/02_casova-os-a-ucinnost-referencni.md` (M02) — autoritativní tabulka platnosti (9. 9. 2025) a účinnosti části první (1. 1. 2027 / 1. 1. 2030 / 1. 1. 2032); § 18 beze změny znění („do 5 let“).
- Aktualizovány krátké odkazy na termíny v M01, M03–M06, M14, M18, `INDEX.md`, slides, `README.md`, šablona referenčního modulu.

**Nezměněno**

- Roadmapa M17 zůstává „do roku 2027“.
- Obsah skeleton modulů M04, M06, M09–M15 (kromě odkazu na termíny v M14).
- Novelizační části zákona (změny jiných předpisů) nejsou součástí workshopového výkladu.

**Předpoklady**

- Platnost 9. 9. 2025 dle vyhlášení ve Sbírce zákonů (PDF / zakonyprolidi.cz).
- Účinnost dle § 34; workshop se zaměřuje na část první.

**Otevřené otázky**

- Žádné nové k termínům části první.

**Doporučený další sprint**

- Doplnit obsah M04, M06 a diagnostických modulů M09–M15.

### 2026-06-09 - Sprint 4: rozdělení obsahu na vysvětlení vs. diagnostiku

**Vytvořeno nebo aktualizováno**

- Podsložky `01_obsah/A_vysvetleni/`, `B_diagnostika/`, `C_akce_a_zaver/`; přesun a přejmenování všech 18 modulů.
- M02 přeformulován na referenční přílohu `02_casova-os-a-ucinnost-referencni.md`.
- Nové šablony: `template_modul_vysvetlujici.md`, `template_modul_diagnosticky.md`, `template_modul_akcni.md`, `template_modul_referencni.md`; `template_modul.md` označena jako deprecated.
- Přestrukturovány všechny moduly podle typu (frontmatter `module_type`, `workshop_part`).
- Vyčištěny pilotní moduly M01, M03, M05 — bez semaforu a sebehodnocení; přidány sekce od kdy platí, dopady, nedorozumění, most do diagnostiky.
- M08 doplněn obsahem přesunutým z diagnostické části M03 (evidence, posouzení povinné osoby).
- Aktualizovány `INDEX.md`, `AGENTS.md`, `README.md`, `00_ZADANI` §8–9, slides, checklist, web struktura.

**Nezměněno**

- Složka `Podklady/` nebyla upravena.
- Finální obsah skeleton modulů M04, M06, M09–M15 zůstává k doplnění (struktura hotová).

**Předpoklady**

- Obsidian wikilinks bez cesty k souboru zůstávají funkční po přesunu do podsložek.
- Termíny platnosti a účinnosti jsou doplněny v M02; § 34 je v `Podklady/`.

**Doporučený další sprint**

- Doplnit obsah skeleton modulů části A (M04, M06) a ověřit právní reference pilotních modulů.
- Doplnit diagnostické moduly M09–M15 podle briefu bloku 5.2–5.8.

### 2026-06-08 14:41-14:43 +02:00 - Sprint 0: inicializace struktury a governance

**Vytvořeno nebo aktualizováno**

- Kořenové soubory `PROJECT.md`, `AGENTS.md` a `README.md`.
- Složky `01_obsah/`, `02_slides/`, `03_checklist/`, `04_assets/`, `04_assets/diagrams/`, `04_assets/images/`, `04_assets/icons/`, `04_assets/exports/`, `05_web/`, `06_export/`, `06_export/pptx/`, `06_export/pdf/`, `06_export/html/` a `templates/`.
- Šablony `templates/template_modul.md`, `templates/template_slide_outline.md` a `templates/template_checklist_item.md`.

**Nezměněno**

- Složka `Podklady/` nebyla upravena.
- Nebyl vytvořen plný obsah modulů v `01_obsah/`.
- Nebyly vytvořeny finální slide outlines, checklisty, webové podklady ani exporty.
- Nebyly doplněny nové právní závěry nad rámec zadání a zdrojů.

**Předpoklady**

- Pokyn neměnit `podklady/` se vztahuje na existující složku `Podklady/`.
- Sprint 0 má založit řízení a technickou strukturu projektu, nikoliv naplnit obsah workshopu.
- Prázdné soubory jednotlivých obsahových modulů v `01_obsah/` nebyly v tomto sprintu založeny, protože aktuální zadání omezuje práci na strukturu, governance soubory a šablony.
- Všechen budoucí právní obsah musí být doložen paragrafem, zdrojem nebo označen jako interpretace.

**Otevřené otázky pro další práci**

- Zda v dalším sprintu založit nejprve prázdné soubory všech 18 modulů, nebo rovnou začít strukturovanými drafty prvních modulů.
- Zda má checklist od začátku vznikat jen jako workshopový nástroj v Markdownu, nebo také s ohledem na budoucí webovou interaktivní verzi.

**Doporučený další sprint**

- Sprint 1: založit 18 obsahových modulů v `01_obsah/` podle seznamu v zadání a podle `templates/template_modul.md`; současně připravit přímé právní odkazy do zdrojů pro bloky 0-4, bez doplňování neověřených právních tvrzení.

### 2026-06-08 14:45-14:51 +02:00 - Sprint 1: skeletony modulů a traceabilita

**Vytvořeno nebo aktualizováno**

- Vytvořeno 18 skeletonů obsahových modulů v `01_obsah/`:
  - `01_uvod-a-smysl-zakona.md`
  - `02_ucinnost-a-casova-osa.md`
  - `03_povinne-osoby.md`
  - `04_dotcene-stavby-vyjimky-prechodna-ustanoveni.md`
  - `05_zakladni-pojmy-ims-dims-dss-cde-kontejner.md`
  - `06_zivotni-cyklus-a-informacni-milniky.md`
  - `07_pripravenost-organizace-uvod.md`
  - `08_evidence-dotcenych-staveb-a-projektu.md`
  - `09_role-a-odpovednosti.md`
  - `10_pozadavky-na-informace.md`
  - `11_interni-pravidla-a-metodiky.md`
  - `12_spolecne-datove-prostredi-technologie.md`
  - `13_smlouvy-zadavani-fidic-spravce-stavby.md`
  - `14_prevzeti-provoz-a-sprava-majetku.md`
  - `15_kapacity-vzdelavani-a-rizeni-implementace.md`
  - `16_shrnuti-diagnostiky.md`
  - `17_roadmapa-do-roku-2027.md`
  - `18_zaver-a-navazujici-kroky.md`
- Vytvořen `01_obsah/INDEX.md` s tabulkou modulů, bloků, účelu, právních referencí a stavu.
- Vytvořen `03_checklist/checklist-pripravenosti.md` jako skeleton oblastí diagnostiky podle bloku 5.
- Vytvořen `02_slides/workshop-obecny-kraje.md` jako skeleton slide outline podle bloků 0-7.
- Vytvořen `05_web/struktura-webu.md` jako velmi hrubý placeholder budoucí webové znalostní báze.
- Aktualizován `PROJECT.md`.

**Nezměněno**

- Složka `Podklady/` nebyla upravena.
- Nebyl vytvořen finální obsah workshopu.
- Nebyly rozpracovány finální texty slidů, checklistové otázky, webové texty ani exporty.
- Nebyly doplněny nové právní povinnosti nad rámec briefu.

**Předpoklady**

- Právní reference v modulech jsou pracovní a pravděpodobné podle zadání; v dalším sprintu musí být ověřeny proti zdrojům.
- Moduly `01-06` a `17-18` mají `checklist_use: false`, protože checklist je zatím soustředěn hlavně na blok 5.
- Moduly `07-16` mají `checklist_use: true`, protože tvoří diagnostickou část workshopu.
- Skeletony používají krátká TODO a minimální draftové body záměrně, aby nevznikl dojem hotového obsahu.

**Chybějící informace**

- Finální délka workshopu a cílový počet slidů.
- Rozhodnutí, zda checklist bude pouze prezentační, nebo také webový interaktivní nástroj.
- Přesné ověření paragrafů z právních zdrojů.
- Míra detailu pro FIDIC, veřejné zakázky a roli správce stavby / engineer.
- Přesná podoba výstupu pro účastníka po workshopu.

**Doporučený další sprint**

- Sprint 2: ověřit právní oporu a zdrojové reference pro moduly 01-06, nastavit způsob přímých Obsidian odkazů do zákona a začít lehké drafty bloků 0-4 bez rozepisování finálních slide textů.

### 2026-06-08 14:53-14:56 +02:00 - Sprint 2: pilotní drafty tří modulů

**Vytvořeno nebo aktualizováno**

- Doplněny pilotní drafty všech 12 sekcí ve třech modulech:
  - `01_obsah/01_uvod-a-smysl-zakona.md`
  - `01_obsah/03_povinne-osoby.md`
  - `01_obsah/05_zakladni-pojmy-ims-dims-dss-cde-kontejner.md`
- U tří pilotních modulů změněn stav ve frontmatteru na `pilot-draft`.
- V `01_obsah/INDEX.md` změněn stav těchto tří modulů na `pilot-draft`.
- Aktualizován tento projektový log.

**Nezměněno**

- Složka `Podklady/` nebyla upravena.
- Ostatní obsahové moduly nebyly draftovány.
- Nebyl vytvořen PowerPoint, finální slide text ani export.
- Nebyla doplněna nová právní tvrzení nad rámec projektového briefu bez označení nejistoty.

**Stylové předpoklady**

- Pilotní moduly používají praktický manažerský tón pro vedení, investice, provoz a související útvary.
- Technické pojmy jsou vysvětlené jednoduše a bez detailní softwarové demonstrace.
- BIM je vysvětlován jako způsob práce s informacemi, nikoliv jako samotný 3D model.
- CDE je vysvětlováno jako společné datové prostředí pro řízenou správu informací, nikoliv jako pouhé úložiště.
- Text záměrně nepůsobí tak, že každá organizace musí automaticky provést rozsáhlou změnu; důraz je na ověření, doložení a nastavení toho, co dnes chybí.

**Právní předpoklady**

- Právní reference vycházejí z projektového briefu, nikoliv z nově provedené detailní právní analýzy.
- U modulů byly použity pravděpodobné vazby: § 1 a § 2 pro účel a základní pojmy, § 3 a návazně § 4 pro povinné osoby, § 2, § 6, § 7, § 8 a § 9 pro základní pojmy.
- Nejisté nebo metodické části jsou označeny jako `interpretace / doporučení` nebo obsahují TODO pro ověření přesného znění.

**Otevřené otázky pro lidskou kontrolu**

- Potvrdit, zda úroveň detailu odpovídá cílovému workshopu pro kraje a veřejné zadavatele.
- Ověřit přesné znění a rozsah právních tvrzení v § 1, § 2, § 3, § 4, § 6, § 7, § 8 a § 9.
- Posoudit, zda je vysvětlení IMS, DiMS, DSS, CDE a informačního kontejneru dostatečně přesné, ale stále srozumitelné pro netechnické publikum.
- Rozhodnout, zda pojem správce stavby / engineer bude v budoucích modulech uváděn dvojjazyčně, nebo se sjednotí jedna preferovaná formulace.
- Rozhodnout, zda `pilot-draft` má zůstat samostatný stav v projektu, nebo se po schválení vrátí na `draft` / přejde na další stav.

**Doporučený další sprint**

- Sprint 3: lidsky zrevidovat tři pilotní moduly, ověřit právní reference proti zdrojům a podle schváleného stylu doplnit další moduly bloků 2-4, zejména `02_ucinnost-a-casova-osa.md`, `04_dotcene-stavby-vyjimky-prechodna-ustanoveni.md` a `06_zivotni-cyklus-a-informacni-milniky.md`.

### 2026-06-09 10:21 +02:00 - Korekce citačního standardu: přímé Obsidian odkazy do zákona

**Vytvořeno nebo aktualizováno**

- Odstraněna pracovní mezivrstva právních map a interních citačních identifikátorů.
- Aktualizován `AGENTS.md`: budoucí práce má používat přímé Obsidian wikilinky do dodaného Markdownového znění zákona a případně důvodové zprávy.
- Aktualizován `templates/template_modul.md`, aby právní opora byla zapisována jako přímý Obsidian odkaz na konkrétní nadpis v zákoně.
- Aktualizovány frontmatter odkazy všech modulů v `01_obsah/` na přímé Obsidian odkazy.
- Dočištěny sekce `## 4. Právní opora` ve skeletonových modulech tak, aby neobsahovaly interní identifikátory.
- Aktualizován `01_obsah/INDEX.md` na přímé Obsidian odkazy.
- Aktualizován `02_slides/workshop-obecny-kraje.md`, aby budoucí prezentace pracovala s přímými odkazy do zákona.
- Aktualizován `03_checklist/checklist-pripravenosti.md`, aby právní oporu uváděl přímými Obsidian odkazy.
- V pilotních modulech M01, M03 a M05 byly doplněny přímé Obsidian odkazy také do hlavního textu u klíčových zákonných termínů a tvrzení.

**Nezměněno**

- Složka `Podklady/` nebyla upravena.
- Nebyl vytvořen PowerPoint ani finální slide text.
- Nebyly doplněny nové věcné povinnosti nad rámec zákonového MD, důvodové zprávy a briefu.

**Předpoklady**

- Znění zákona i důvodová zpráva zůstávají ve složce `Podklady/` jako zdrojové dokumenty.
- Proklik má vést přímo na konkrétní nadpis v zákonovém MD, typicky na paragraf, odstavec, písmeno nebo definici pojmu.
- V běžném textu lze používat alias Obsidian odkazu, například pro zvýraznění termínu v textu.
- V Markdown tabulkách je bezpečnější používat Obsidian odkazy bez aliasu, protože alias používá znak `|`, který koliduje se syntaxí tabulky.
- Důvodová zpráva slouží hlavně pro vysvětlení smyslu ustanovení; právní tvrzení se má opírat primárně o text zákona.

**Otevřené otázky**

- § 34 je doplněn v zákonovém MD; při dalším prolinkování ověřit odkazy na odstavce a písmena.
- Je potřeba ověřit, jak přesně jsou v zákonovém MD členěny odstavce a písmena tam, kde budeme chtít odkazovat detailněji než na paragraf.
- Je potřeba při dalším psaní rozhodnout, které termíny budou odkazované při každém prvním výskytu v modulu a které pouze tam, kde nesou právní tvrzení.

**Doporučený další sprint**

- Sprint 3: lidsky zkontrolovat prolinkování pilotních modulů M01, M03 a M05 a po schválení stejné pravidlo rozšířit na další moduly.
- Při stejném sprintu ověřit, zda zdrojový zákonový MD obsahuje požadované nadpisy pro odkazování na odstavce a písmena; pokud ne, navrhnout nedestruktivní způsob jejich doplnění po potvrzení uživatelem.
- Teprve po schválení stylu odkazování pokračovat v draftování dalších modulů.

## 5. Open questions

Otevřené body převzaté ze zadání:

- Finální forma checklistu připravenosti.
- Zda bude checklist pouze v prezentaci, nebo později jako webový nástroj.
- Jak detailně zapracovat FIDIC v základní verzi workshopu.
- Zda připravit varianty pro kraje, nemocnice, dopravní infrastrukturu a příspěvkové organizace.
- Jaký bude přesný výstup pro účastníka po workshopu.
- Zda a kdy připravit webovou znalostní bázi pro absolventy workshopu.
- Zda připravit samostatný navazující technický workshop ke společnému datovému prostředí a CDE workflow.

## 6. Next recommended actions

Doporučený Sprint 12:

- Obsahová revize modulu `A_vysvetleni/04_dotcene-stavby-vyjimky-prechodna-ustanoveni.md`.
- Doplnit §13 Detail pro web u modulů `B_diagnostika/08`–`15` a příklady Controlis do §4 tam, kde budou k dispozici.
- Synchronizovat finální slide outline bloku 5 včetně příkladů z §12.
- Lidská revize právních odkazů v diagnostických modulech.
- Zatím nepřipravovat finální PowerPoint ani finální webové texty.
