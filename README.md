# Workshop k zákonu č. 330/2025 Sb.

Tento projekt slouží jako Markdown obsahová báze pro workshop k zákonu č. 330/2025 Sb. o správě informací o stavbě a vystavěném prostředí.

Workshop je určen hlavně pro veřejné zadavatele, modelově pro kraje a jejich organizace. Má být praktický, manažersky srozumitelný a použitelný pro vedení, investiční útvary, provoz / správu majetku, právní oddělení, veřejné zakázky a případně IT.

## Stav projektu (červen 2026)

Obsah je rozdělen do částí A (vysvětlení), B (diagnostika) a C (akce a závěr). Přehled modulů a stavů je v `01_obsah/INDEX.md`.

| Oblast | Stav | Poznámka |
| --- | --- | --- |
| Část A — vysvětlení (`01`–`05`) | částečně hotovo | Moduly `01`–`03` a `05` mají obsahový draft; `04` zůstává skeleton s TODO |
| Část B — diagnostika (`07`–`16`) | jádro hotovo | Moduly `08`–`15` mají §1–§9 včetně semaforu; chybí §10–§12 (slide verze, web, poznámky řečníka u většiny modulů) |
| Část C — akce (`17`–`18`) | skeleton | Struktura a základní texty; TODO u konkrétních doporučení |
| Referenční příloha | draft | `reference/casova-os-a-ucinnost-referencni.md` |
| Checklist | pracovní draft | Semaforová kritéria pro oblasti `08`–`15` |
| Slides | skeleton | `02_slides/workshop-obecny-kraje.md` — osnova bloků, bez finálních textů slidů |
| Web | placeholder | `05_web/struktura-webu.md` |
| Exporty | nezahájeno | Složka `06_export/` připravena, bez výstupů |

**Co zatím není:** finální PowerPoint, PDF/HTML exporty, webové texty, lidská revize právních odkazů, rozšíření modulu 13 o FIDIC a roli správce stavby.

## Zdroj pravdy

Primárním zdrojem pravdy je Markdown. PowerPoint, PDF a HTML budou až exportní nebo prezentační formy.

| Dokument | Účel |
| --- | --- |
| `00_ZADANI_A_STRUKTURA_WORKSHOPU.md` | Závazné zadání, dramaturgie workshopu a struktura bloků |
| `PROJECT.md` | Projektový deník, rozhodnutí a doporučené další kroky |
| `AGENTS.md` | Pravidla pro práci Codexu / AI nad repozitářem |
| `01_obsah/INDEX.md` | Mapování modulů na workshopové bloky a stavy |
| `Podklady/` | Zdrojové právní a metodické podklady (bez úprav v běžné práci) |

## Struktura repozitáře

```text
00_ZADANI_A_STRUKTURA_WORKSHOPU.md   zadání a struktura workshopu
AGENTS.md                            pravidla pro AI asistenty
PROJECT.md                           projektový deník
README.md                            tento soubor

01_obsah/
  INDEX.md
  A_vysvetleni/          moduly 01_–05_ (bloky 0–4)
  B_diagnostika/         moduly 07_–16_ (blok 5)
  C_akce_a_zaver/        moduly 17_–18_ (bloky 6–7)
  reference/             casova-os-a-ucinnost-referencni.md

02_slides/               osnovy prezentací
03_checklist/            checklist připravenosti
04_assets/               diagramy, obrázky, ikony, exports/
05_web/                  budoucí webová znalostní báze
06_export/               pptx/, pdf/, html/ (zatím prázdné)
templates/               šablony modulů, slidů a checklistu
Podklady/                zákon, důvodová zpráva, PDF katalog BIM
```

## Šablony

Pro nové moduly používej šablonu podle složky:

- `templates/template_modul_vysvetlujici.md` → `A_vysvetleni/`
- `templates/template_modul_diagnosticky.md` → `B_diagnostika/`
- `templates/template_modul_akcni.md` → `C_akce_a_zaver/`
- `templates/template_modul_referencni.md` → `reference/`

Stará `templates/template_modul.md` je deprecated.

## Základní pravidla tvorby

- Psát česky a srozumitelně pro netechnické publikum.
- Nevykreslovat BIM jako pouhý 3D model.
- Nevykreslovat CDE jako pouhé dokumentové úložiště.
- Používat „účel užití“ místo „use case“.
- Používat „vystavěné prostředí“ místo „built environment“.
- Nepřekládat „digital building logbook“, pokud to není výslovně požadováno.
- Každé hlavní právní tvrzení doložit Obsidian odkazem do zákona v `Podklady/` nebo označit jako interpretaci.
- Nevymýšlet povinnosti nad rámec zdrojů.

## Doporučený další krok

Viz `PROJECT.md` — sekce „Next recommended actions“. Aktuální priorita:

1. Obsahová revize `A_vysvetleni/04_dotcene-stavby-vyjimky-prechodna-ustanoveni.md`
2. Doplnit §10–§12 u modulů `B_diagnostika/07`–`16` a synchronizovat slides
3. Lidská revize právních odkazů v doplněných diagnostických modulech
