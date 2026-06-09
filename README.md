# Workshop k zákonu č. 330/2025 Sb.

Tento projekt slouží jako Markdown obsahová báze pro workshop k zákonu č. 330/2025 Sb. o správě informací o stavbě a vystavěném prostředí.

Workshop je určen hlavně pro veřejné zadavatele, modelově pro kraje a jejich organizace. Má být praktický, manažersky srozumitelný a použitelný pro vedení, investiční útvary, provoz / správu majetku, právní oddělení, veřejné zakázky a případně IT.

## Stav projektu

Obsahové moduly jsou rozděleny do částí A (vysvětlení), B (diagnostika) a C (akce a závěr). Tři pilotní moduly části A mají draft obsah; diagnostické moduly mají strukturu podle metodiky bloku 5.

## Zdroj pravdy

Primárním zdrojem pravdy je Markdown. PowerPoint, PDF a HTML budou až exportní nebo prezentační formy.

Závazné zadání je v souboru `00_ZADANI_A_STRUKTURA_WORKSHOPU.md`. Projektový log a pracovní rozhodnutí jsou v `PROJECT.md`. Pravidla pro budoucí běhy Codexu jsou v `AGENTS.md`.

## Struktura

```text
01_obsah/                obsahové moduly (A_vysvetleni, B_diagnostika, C_akce_a_zaver)
02_slides/               osnovy a návrhy prezentací
03_checklist/            checklist připravenosti a scoring
04_assets/               diagramy, obrázky, ikony a exportované vizuály
05_web/                  budoucí webová znalostní báze
06_export/               exporty do PPTX, PDF a HTML
templates/               šablony pro moduly, slide outlines a checklistové položky
Podklady/                zdrojové podklady, bez úprav v běžné práci
```

## Základní pravidla tvorby

- Psát česky a srozumitelně pro netechnické publikum.
- Nevykreslovat BIM jako pouhý 3D model.
- Nevykreslovat CDE jako pouhé dokumentové úložiště.
- Používat "účel užití" pro "use case".
- Používat "vystavěné prostředí" pro "built environment".
- Nepřekládat "digital building logbook", pokud to není výslovně požadováno.
- Každé hlavní právní tvrzení doložit paragrafem nebo jasně označit jako interpretaci.
- Nevymýšlet povinnosti nad rámec zdrojů.

## Doporučený další krok

Další práce: doplnit obsah skeleton modulů (`04_dotcene-stavby`, `05_zivotni-cyklus`, diagnostika `09`–`15`); přehled modulů je v `01_obsah/INDEX.md`; termíny účinnosti v `reference/casova-os-a-ucinnost-referencni.md` a § 34 v `Podklady/`.
