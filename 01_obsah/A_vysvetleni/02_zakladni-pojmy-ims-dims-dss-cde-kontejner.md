---
title: "Základní pojmy: IMS, DiMS, DSS, CDE a informační kontejner"
audience:
  - vedeni
  - investice
  - provoz
  - pravo_a_zadavani
  - it
depth: zaklad
slide_use: true
web_use: true
checklist_use: false
legal_refs:
  - "[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 2 Vymezení pojmů|§ 2 Vymezení pojmů]]"
  - "[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 4 Povinné pořizování a udržování informačního modelu stavby|§ 4 Povinné pořizování a udržování IMS]]"
  - "[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 6 Obsah informačního modelu stavby|§ 6 Obsah IMS]]"
  - "[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 7 Vybrané sady informací|§ 7 Vybrané sady informací]]"
  - "[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 8 Datový standard stavby|§ 8 Datový standard stavby]]"
  - "[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 9 Společné datové prostředí|§ 9 Společné datové prostředí]]"
source_refs:
  - "00_ZADANI_A_STRUKTURA_WORKSHOPU.md"
  - "[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 2 (Vymezení pojmů)|důvodová zpráva k § 2]]"
  - "[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 4 (Povinné pořizování a udržování informačního modelu stavby)|důvodová zpráva k § 4]]"
  - "[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 6 (Obsah informačního modelu stavby)|důvodová zpráva k § 6]]"
  - "[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 7 (Vybrané sady informací)|důvodová zpráva k § 7]]"
  - "[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 8 (Datový standard stavby)|důvodová zpráva k § 8]]"
  - "[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 9 (Společné datové prostředí)|důvodová zpráva k § 9]]"
status: draft
---

# Základní pojmy: IMS, DiMS, DSS, CDE a informační kontejner

## 1. Hlavní sdělení

- Jádrem povinnosti je, že [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(2) Povinná osoba pořizuje a udržuje informační model stavby ve společném datovém prostředí, pokud tento zákon dále nestanoví jinak.|povinná osoba pořizuje a udržuje informační model stavby ve společném datovém prostředí]].
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#b) informačním modelem stavby digitální reprezentace fyzických a funkčních charakteristik stavby a dalších informací spojených s celým životním cyklem stavby,|Informační model stavby]] není pouze digitální 3D model; [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#e) společným datovým prostředím soubor nástrojů a požadavků, prostřednictvím kterých se uchovává, spravuje a sdílí obsah informačního modelu stavby nebo jeho části.|společné datové prostředí]] není jen dokumentové úložiště.

## 2. Praktická otázka

Co zákon požaduje pořizovat a udržovat, jak a kde — a jaké pojmy k tomu potřebujeme znát?

## 3. Jednoduché vysvětlení pro workshop

### Co zákon požaduje

Zákon ukládá [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 3 Povinné osoby|povinné osobě]] [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(2) Povinná osoba pořizuje a udržuje informační model stavby ve společném datovém prostředí, pokud tento zákon dále nestanoví jinak.|pořizovat a udržovat informační model stavby ve společném datovém prostředí]]. Totéž vyjadřuje [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(1) Povinná osoba pořizuje informační model stavby ve společném datovém prostředí.|§ 9 odst. 1]]. Udržování znamená, že IMS musí obsahovat aktuální informace alespoň o stavebně-technickém a požárně-bezpečnostním řešení a o požadavcích na užívání a údržbu stavby — viz [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(3) Povinná osoba udržuje informační model stavby tak, aby obsahoval aktuální informace alespoň o stavebně-technickém a požárně-bezpečnostním řešení stavby a aktuální informace vyplývající z požadavků kladených na stavbu, její užívání nebo údržbu podle jiného právního předpisu|§ 4 odst. 3]]. Za jakých podmínek povinnost vzniká u konkrétní stavby řeší moduly [[03_povinne-osoby|povinných osob]] a [[04_dotcene-stavby-vyjimky-prechodna-ustanoveni|dotčených staveb]].

### Jak to organizace naplňuje

**Kde a jak:** [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#e) společným datovým prostředím soubor nástrojů a požadavků, prostřednictvím kterých se uchovává, spravuje a sdílí obsah informačního modelu stavby nebo jeho části.|Společné datové prostředí]] (CDE) je soubor nástrojů a požadavků pro uchovávání, správu a sdílení IMS. Musí umožnit [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#a) správou informací o stavbě standardizované postupy pořizování, poskytování, udržování, využívaní a uchovávání informačního modelu stavby,|správu informací o stavbě]], tvorbu transakčních protokolů a předání IMS nebo jeho části — viz [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(2) Společné datové prostředí musí umožňovat|§ 9 odst. 2]].

**Pravidla pro data:** [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#d) datovým standardem stavby specifikace požadavků na informace o stavbě vyplývajících z potřeb přípravy, provádění, užívání, údržby, provádění změn a odstraňování stavby,|Datový standard stavby]] (DSS) stanoví, jak mají být informace strukturovány — zejména pro [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#a) ucelenou část představující prostorové uspořádání a charakteristiky stavby, jejích konstrukcí a prvků ve strukturované podobě (dále jen „digitální model stavby“),|digitální model stavby]] v otevřeném strojově čitelném formátu — viz [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(1) Digitální model stavby se pořizuje elektronicky v otevřeném strojově čitelném formátu v jednotném datovém standardu stavby. Datový standard stavby zveřejňuje Úřad pro technickou normalizaci, metrologii a státní zkušebnictví na internetových stránkách. Požadavky na obsah a tvorbu datového standardu stavby stanoví prováděcí právní předpis.|§ 8 odst. 1]].

**Proces:** [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#a) správou informací o stavbě standardizované postupy pořizování, poskytování, udržování, využívaní a uchovávání informačního modelu stavby,|Správa informací o stavbě]] je způsob, jak organizace požaduje, vytváří, kontroluje, sdílí a předává informace — v praxi probíhá v CDE, ne mimo něj.

### Z čeho se IMS skládá

[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#b) informačním modelem stavby digitální reprezentace fyzických a funkčních charakteristik stavby a dalších informací spojených s celým životním cyklem stavby,|Informační model stavby]] (IMS) je širší než prostorový model. Podle [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(1) Informační model stavby obsahuje v závislosti na fázi životního cyklu stavby alespoň|§ 6 odst. 1]] zahrnuje mimo jiné [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#a) ucelenou část představující prostorové uspořádání a charakteristiky stavby, jejích konstrukcí a prvků ve strukturované podobě (dále jen „digitální model stavby“),|digitální model stavby]] (DiMS), informace o harmonogramu, povolení, nákladech, užívání a údržbě, dokumentaci stavby a záznamy o správních úkonech. DiMS je tedy část IMS, ne jeho náhrada.

Z IMS se pořizují [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(1) Informační model stavby obsahuje informace, ze kterých se pořizují vybrané sady informací, které tvoří jeho ucelené části (dále jen „informační kontejner“).|informační kontejnery]] — ucelené balíčky informací pro konkrétní účel. Může jít o dokument, model, datový soubor nebo jiný soubor informací, se kterým lze nakládat, kontrolovat ho a předávat.

### Kdy — jen náznak

Zákon dále stanoví informační milníky: v určitých fázích životního cyklu stavby se z IMS pořizují informační kontejnery pro konkrétní účely. Detail milníků a termínů je v modulu [[05_zivotni-cyklus-a-informacni-milniky|životní cyklus a informační milníky]].

### Pojmy jako nástroje k pochopení povinnosti

Pojmy z [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 2 Vymezení pojmů|§ 2]] nejsou samoúčelný slovníček — pomáhají pochopit, co organizace musí zajištěním naplnit:

- **[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#a) správou informací o stavbě standardizované postupy pořizování, poskytování, udržování, využívaní a uchovávání informačního modelu stavby,|Správa informací o stavbě]]** — proces, který organizace musí nastavit a řídit.
- **[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#b) informačním modelem stavby digitální reprezentace fyzických a funkčních charakteristik stavby a dalších informací spojených s celým životním cyklem stavby,|Informační model stavby]]** — hlavní předmět povinnosti; cíl, který se pořizuje a udržuje.
- **[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#d) datovým standardem stavby specifikace požadavků na informace o stavbě vyplývajících z potřeb přípravy, provádění, užívání, údržby, provádění změn a odstraňování stavby,|Datový standard stavby]]** — pravidla pro strukturu a kvalitu dat, zejména DiMS.
- **[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#e) společným datovým prostředím soubor nástrojů a požadavků, prostřednictvím kterých se uchovává, spravuje a sdílí obsah informačního modelu stavby nebo jeho části.|Společné datové prostředí]]** — prostředí a nástroje, kde IMS vzniká a kde probíhá správa informací.
- **Informační kontejner** — pracovní jednotka pro předání části IMS v daném milníku (definice [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(1) Informační model stavby obsahuje informace, ze kterých se pořizují vybrané sady informací, které tvoří jeho ucelené části (dále jen „informační kontejner“).|§ 7 odst. 1]]).

Zákon pracuje také s [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#c) informačním modelem vystavěného prostředí digitální reprezentace fyzických a funkčních charakteristik vystavěného prostředí a dalších účelově seskupených informací o území, stavbách a vztazích týkajících se vystavěného prostředí,|informačním modelem vystavěného prostředí]]; tento workshop se zaměřuje na stavby a IMS.

Interpretace / doporučení: Zjednodušená vysvětlení v tomto modulu jsou didaktická. Mají pomoci netechnickému publiku a nenahrazují přesné zákonné definice.

## 4. Právní opora

- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 2 Vymezení pojmů|§ 2 Vymezení pojmů]].
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 4 Povinné pořizování a udržování informačního modelu stavby|§ 4 Povinné pořizování a udržování informačního modelu stavby]].
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 6 Obsah informačního modelu stavby|§ 6 Obsah informačního modelu stavby]].
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 7 Vybrané sady informací|§ 7 Vybrané sady informací]] (definice informačního kontejneru).
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 8 Datový standard stavby|§ 8 Datový standard stavby]].
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 9 Společné datové prostředí|§ 9 Společné datové prostředí]].
- Vysvětlující zdroje: [[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 2 (Vymezení pojmů)|důvodová zpráva k § 2]], [[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 4 (Povinné pořizování a udržování informačního modelu stavby)|důvodová zpráva k § 4]], [[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 6 (Obsah informačního modelu stavby)|důvodová zpráva k § 6]], [[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 9 (Společné datové prostředí)|důvodová zpráva k § 9]].

## 5. Od kdy to platí

- Definice pojmů v [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 2 Vymezení pojmů|§ 2]] nabývají účinnosti **1. 1. 2027** spolu se základní účinností části první.
- Povinnosti k obsahu IMS, DSS a CDE (§ 4 odst. 2–3, § 6–9) se vážou na stejný termín; výjimky u § 7 písm. e) a odst. 3 až od **1. 1. 2032** — viz [[casova-os-a-ucinnost-referencni|referenční příloha časové osy]].

## 6. Praktické dopady

- Bez pochopení povinnosti a pojmů nelze srozumitelně zadat požadavky na informace ve veřejných zakázkách.
- Pojmy se musí promítnout do zadávací dokumentace, smluvních příloh a interních pravidel — ne jen do technické diskuse.
- Požadavky na informace se formulují podle účelu užití, ne podle dojmu, že „nějaký BIM model stačí“.

## 7. Častá nedorozumění

- BIM je prezentován jako vizualizace nebo 3D model, ne jako způsob [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#a) správou informací o stavbě standardizované postupy pořizování, poskytování, udržování, využívaní a uchovávání informačního modelu stavby,|řízení informací o stavbě]].
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#e) společným datovým prostředím soubor nástrojů a požadavků, prostřednictvím kterých se uchovává, spravuje a sdílí obsah informačního modelu stavby nebo jeho části.|CDE]] je totéž co sdílený disk nebo dokumentové úložiště.
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#a) ucelenou část představující prostorové uspořádání a charakteristiky stavby, jejích konstrukcí a prvků ve strukturované podobě (dále jen „digitální model stavby“),|Digitální model stavby]] je zaměňován za celý [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#b) informačním modelem stavby digitální reprezentace fyzických a funkčních charakteristik stavby a dalších informací spojených s celým životním cyklem stavby,|informační model stavby]].

## 8. Otázky k ověření porozumění

- Co je jádrem povinnosti podle [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(2) Povinná osoba pořizuje a udržuje informační model stavby ve společném datovém prostředí, pokud tento zákon dále nestanoví jinak.|§ 4 odst. 2]] a kde probíhá správa informací?
- Jaký je rozdíl mezi [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#a) ucelenou část představující prostorové uspořádání a charakteristiky stavby, jejích konstrukcí a prvků ve strukturované podobě (dále jen „digitální model stavby“),|digitálním modelem stavby]] a [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#b) informačním modelem stavby digitální reprezentace fyzických a funkčních charakteristik stavby a dalších informací spojených s celým životním cyklem stavby,|informačním modelem stavby]]?
- K čemu slouží [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#d) datovým standardem stavby specifikace požadavků na informace o stavbě vyplývajících z potřeb přípravy, provádění, užívání, údržby, provádění změn a odstraňování stavby,|datový standard stavby]] a [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#e) společným datovým prostředím soubor nástrojů a požadavků, prostřednictvím kterých se uchovává, spravuje a sdílí obsah informačního modelu stavby nebo jeho části.|společné datové prostředí]] v naplnění povinnosti?

## 9. Most do dalších modulů a diagnostiky

Po pochopení povinnosti a pojmů následuje otázka, zda je organizace [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 3 Povinné osoby|povinnou osobou]] — viz [[03_povinne-osoby|povinné osoby]]. Informační milníky a termíny řeší [[05_zivotni-cyklus-a-informacni-milniky|životní cyklus a informační milníky]]. Schopnost pojmy používat v praxi ověříme v diagnostice: [[10_pozadavky-na-informace|požadavky na informace]] a [[12_spolecne-datove-prostredi-technologie|společné datové prostředí a technologie]].

## 10. Poznámky pro řečníka

Modul držet krátký a vést logikou co → jak → z čeho → kdy (náznak) → pojmy. Nezacházet do detailů datových formátů, modelovacích nástrojů ani ISO procesů, pokud se účastníci neptají.

Dobře funguje opakovat větu: „Model je jen jedna možná podoba informace. Podstatné je, zda informace slouží rozhodnutí, kontrole, předání nebo provozu.“

Pokud účastníci začnou řešit konkrétní CDE produkty, vrátit se k otázkám: kdo má jakou roli, jak probíhá schvalování, jak se sledují verze, jak se informace přebírají a zda jsou použitelné pro provoz.

## 11. Slide verze

- Povinná osoba pořizuje a udržuje informační model stavby ve společném datovém prostředí.
- IMS ≠ 3D model; CDE ≠ sdílený disk — jde o řízenou správu informací po celý životní cyklus.
- DiMS, DSS a informační kontejner jsou nástroje k naplnění této povinnosti, ne samostatný cíl.

## 12. Detail pro web
