# AGENTS.md

## Pravidla pro budoucí práci Codexu

- Nejdříve přečti `00_ZADANI_A_STRUKTURA_WORKSHOPU.md` a `PROJECT.md`.
- Pracuj česky, srozumitelně a prakticky pro veřejné zadavatele: vedení, investice, provoz / správu majetku, právní oddělení, veřejné zakázky a případně IT.
- Primárním zdrojem pravdy je Markdown. PowerPoint, PDF a HTML jsou exporty.
- Bez výslovného zadání neměň složku `Podklady/`.
- Nepiš plný obsah workshopu, pokud úkol žádá jen strukturu, governance nebo šablony.
- Pro nové moduly používej správnou šablonu podle složky: `templates/template_modul_vysvetlujici.md` (`A_vysvetleni/`), `templates/template_modul_diagnosticky.md` (`B_diagnostika/`), `templates/template_modul_akcni.md` (`C_akce_a_zaver/`), `templates/template_modul_referencni.md` (`reference/`). Stará `template_modul.md` je deprecated.
- Typ modulu a pořadí ve workshopu určuje složka a prefix v názvu souboru; mapování na workshopové bloky je v `01_obsah/INDEX.md`.
- Vysvětlující moduly (`A_vysvetleni/`) nepoužívají semafor ani sebehodnocení připravenosti; diagnostika začíná od `07_`.
- Účinnost: krátký kontext v příslušných modulech části A, autoritativní přehled v `reference/casova-os-a-ucinnost-referencni.md`, zkrácené zopakování v `18_zaver-a-navazujici-kroky`.
- Pro slide outlines používej `templates/template_slide_outline.md`.
- Pro checklistové položky používej `templates/template_checklist_item.md`.
- Právní oporu uváděj přímo jako Obsidian wikilink do Markdownového zákona v `Podklady/`, např. `[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 3 Povinné osoby|povinná osoba]]`.
- Pokud je potřeba vysvětlit smysl ustanovení, odkazuj přímo na důvodovou zprávu, např. `[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 3 (Povinné osoby)|důvodová zpráva k § 3]]`.
- Nepoužívej mezivrstvy typu mapa zákona, mapa modulů ani interní citační identifikátory.
- Zákonné termíny v textu odkazuj přímo na konkrétní termín, paragraf, odstavec nebo písmeno v zákonovém MD pomocí Obsidian odkazu s `#`.
- BIM nepopisuj jako pouhý 3D model.
- CDE nepopisuj jako pouhé dokumentové úložiště.
- Pro "use case" používej "účel užití".
- Pro "built environment" používej "vystavěné prostředí".
- "digital building logbook" nepřekládej, pokud to uživatel výslovně nevyžádá.
- Každé hlavní právní tvrzení musí mít přímý Obsidian odkaz do zákona nebo být označeno jako interpretace.
- Nevymýšlej právní povinnosti nad rámec dostupných zdrojů.
- Smlouvy, zadávání, FIDIC, roli správce stavby / engineer a CDE chápej jako propojený systém řízení projektu.
- Diagnostiku připravenosti veď pro organizaci jako celek, ne jen pro jeden projekt.
- Příklady z praxe patří do diagnostických modulů `B_diagnostika/08`–`15` jako `## 4. Příklad z praxe` (typická situace, lepší stav, otázka pro diskusi, zdroj). Jsou interpretací / ilustrací, ne právní povinností; primárně z `Podklady/` nebo s `TODO: doplnit příklad z praxe Controlis`. Slide text odvozuj v `## 12. Slide verze`.
- Na konci každého významného sprintu aktualizuj `PROJECT.md`: datum, rozsah práce, co se neměnilo, předpoklady, otevřené otázky a další doporučený krok.

## Složky

- `01_obsah/` - Markdown moduly: `A_vysvetleni/`, `B_diagnostika/`, `C_akce_a_zaver/`, `reference/`, `INDEX.md`. Autoritativní cesty k modulům jsou v podsložkách, ne v kořeni `01_obsah/`.
- `02_slides/` - osnovy a návrhy prezentací.
- `03_checklist/` - checklist připravenosti a scoring.
- `04_assets/` - diagramy, obrázky, ikony a exportované vizuály; `04_assets/exports/` obsahuje extrakce a mapování podkladů (např. PDF katalog BIM).
- `05_web/` - budoucí webová znalostní báze.
- `06_export/` - výstupy do PPTX, PDF a HTML.
- `templates/` - šablony pro opakovanou tvorbu.
- `Podklady/` - zdrojové podklady (zákon, důvodová zpráva, PDF); bez úprav v běžné práci.
