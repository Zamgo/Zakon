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

## 11. Snímky prezentace

### Snímek 1 – Co zákon požaduje: pořizovat IMS ve CDE
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(2) Povinná osoba pořizuje a udržuje informační model stavby ve společném datovém prostředí, pokud tento zákon dále nestanoví jinak.|Povinná osoba pořizuje a udržuje informační model stavby ve společném datovém prostředí]] — to je jádro povinnosti
- Zákon neurčuje konkrétní software — určuje povinnost řízeně spravovat informace o stavbě
- IMS musí být aktuální: stavebně-technické řešení, požadavky na užívání a údržbu ([[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(3) Povinná osoba udržuje informační model stavby tak, aby obsahoval aktuální informace alespoň o stavebně-technickém a požárně-bezpečnostním řešení stavby a aktuální informace vyplývající z požadavků kladených na stavbu, její užívání nebo údržbu podle jiného právního předpisu|§ 4 odst. 3]])
- Platí od 1. 1. 2027 ([[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 34|§ 34]])

#### Poznámky

- Vycházíme z předchozího modulu — co zákon vůbec přikazuje. Zákon říká: povinná osoba pořizuje a udržuje informační model stavby ve společném datovém prostředí.
- Zdůraznit slovo „udržuje" — nestačí IMS jednou vytvořit a odložit. Musí být aktuální po celý životní cyklus, minimálně co se týká stavebně-technického řešení a požadavků na provoz.
- Zákon neurčuje konkrétní produkt ani platformu — určuje povinnost. Volba nástroje je věc organizace; splnění povinnosti závisí na tom, zda nástroj naplňuje požadavky § 9.
- *Čas: ~3 min | Povinný*

### Snímek 2 – IMS: víc než 3D model
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#b) informačním modelem stavby digitální reprezentace fyzických a funkčních charakteristik stavby a dalších informací spojených s celým životním cyklem stavby,|Informační model stavby]] = digitální reprezentace fyzických a funkčních charakteristik stavby + informace po celý životní cyklus
- Zahrnuje: digitální model stavby (DiMS), harmonogram, náklady, dokumentaci, záznamy o správních úkonech, požadavky pro provoz ([[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(1) Informační model stavby obsahuje v závislosti na fázi životního cyklu stavby alespoň|§ 6 odst. 1]])
- DiMS je jen prostorová část IMS — IMS je širší celek

#### Poznámky

- Nejčastější nedorozumění: „IMS = 3D model". Ve skutečnosti je DiMS jen jedna složka IMS.
- IMS obsahuje podle § 6 také: harmonogram, informace o povolení, o investičních nákladech, o užívání a údržbě, dokumentaci stavby a záznamy o správních úkonech. Prostorový model je jen část.
- Praktická otázka do sálu: „Která z těchto informací dnes ve vaší organizaci chybí nebo se nedohledá?"
- Zeptat se: „Co si myslíte, že je v IMS jinak než v projektové dokumentaci, na kterou jste zvyklí?"
- *Čas: ~3 min | Povinný*

### Snímek 3 – CDE: ne jen sdílený disk
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#e) společným datovým prostředím soubor nástrojů a požadavků, prostřednictvím kterých se uchovává, spravuje a sdílí obsah informačního modelu stavby nebo jeho části.|Společné datové prostředí]] = soubor nástrojů a požadavků pro uchovávání, správu a sdílení IMS
- CDE musí umožňovat: transakční protokoly, řízené sdílení, předání IMS nebo jeho části ([[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(2) Společné datové prostředí musí umožňovat|§ 9 odst. 2]])
- Sdílená složka na síti nebo e-mail požadavky na CDE nesplňují

#### Poznámky

- CDE se v praxi zaměňuje se sdíleným diskem, SharePointem nebo e-mailovou komunikací. To nestačí.
- Zákon vyžaduje, aby CDE umožňoval transakční protokoly — tj. dohledatelnou historii, kdo co kdy schválil nebo předal. Jen „máme složku" nestačí.
- Klíčový rozdíl: v CDE probíhá řízená správa informací — s verzemi, kontrolami, přístupy a protokoly. Sdílená složka je jen úložiště.
- Zeptat se: „Kde dnes ve vaší organizaci probíhá předání dokumentace mezi projektantem a investicí? Je to dohledatelné?"
- *Čas: ~3 min | Povinný*

### Snímek 4 – Datový standard stavby (DSS)
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#d) datovým standardem stavby specifikace požadavků na informace o stavbě vyplývajících z potřeb přípravy, provádění, užívání, údržby, provádění změn a odstraňování stavby,|Datový standard stavby]] = specifikace požadavků na informace — jak mají být strukturovány a v jakém formátu
- Digitální model stavby se pořizuje v otevřeném strojově čitelném formátu ([[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(1) Digitální model stavby se pořizuje elektronicky v otevřeném strojově čitelném formátu v jednotném datovém standardu stavby. Datový standard stavby zveřejňuje Úřad pro technickou normalizaci, metrologii a státní zkušebnictví na internetových stránkách. Požadavky na obsah a tvorbu datového standardu stavby stanoví prováděcí právní předpis.|§ 8 odst. 1]])
- DSS zveřejňuje ÚNMZ; detail doplní prováděcí předpis

#### Poznámky

- DSS je standard, který říká: takto mají data vypadat, aby je šlo sdílet, kontrolovat a používat. Zákon o tom mluví z pohledu povinnosti pořizovat DiMS v otevřeném formátu.
- Konkrétní obsah DSS upřesní prováděcí předpis — v době workshopu je třeba s touto nejistotou počítat.
- Pro zadavatele je praktický dopad: požadavky na formát dat budou muset být součástí zadávací dokumentace.
- *Čas: ~2 min | Povinný*

### Snímek 5 – Informační kontejner: balíček pro konkrétní milník
- Z IMS se pořizují [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(1) Informační model stavby obsahuje informace, ze kterých se pořizují vybrané sady informací, které tvoří jeho ucelené části (dále jen „informační kontejner").|informační kontejnery]] — ucelené části IMS pro konkrétní účel ([[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 7 Vybrané sady informací|§ 7]])
- Kontejner = dokument, model, datový soubor nebo jiný soubor informací, se kterým lze nakládat, kontrolovat ho a předávat
- Každý milník (povolení, provádění, kolaudace, převzetí) → příslušný kontejner

#### Poznámky

- Informační kontejner je klíčový pojem pro pochopení informačních milníků, které uvidíme v modulu 5.
- Jednoduše: zákon říká, že v určitých momentech (povolení, zadání VZ, kolaudace, převzetí) musíte mít připraven balíček informací — kontejner — pro daný účel.
- Kontejner může být model, dokument, kombinace. Zákon ho definuje jako ucelenou část IMS.
- Připomenout: obsah a strukturu kontejnerů pro jednotlivé milníky doplní prováděcí předpis (§ 7 odst. 5).
- *Čas: ~2 min | Povinný*

### Snímek 6 – Pět pojmů jako nástroje (souhrn)
- **Správa informací o stavbě** — proces, který organizace nastavuje a řídí
- **IMS** — co se pořizuje a udržuje (víc než 3D model)
- **CDE** — kde a jak (víc než sdílený disk)
- **DSS** — pravidla pro strukturu a formát dat
- **Informační kontejner** — balíček informací pro konkrétní milník a účel

#### Poznámky

- Snímek slouží jako krátké zopakování. Pojmy nejsou cíl — jsou nástroj k pochopení povinnosti.
- Klíčová věta ke zopakování: „Zákon říká: pořizuj a udržuj IMS ve CDE. Ostatní pojmy vysvětlují, co IMS obsahuje, jak má CDE fungovat, v jaké struktuře data vznikají a jak se informace předávají v jednotlivých milnících."
- Zeptat se: „Který z těchto pojmů vám dělal největší problém? Kde si nejste jistí?"
- Připomenout, že kdo a které stavby: to přijde v dalším modulu.
- *Čas: ~2 min | Povinný*

## 12. Detail pro web
