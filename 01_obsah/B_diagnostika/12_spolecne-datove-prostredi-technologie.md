---
title: "Společné datové prostředí, nástroje a technologie"
audience:
  - vedeni
  - investice
  - provoz
  - pravo_a_zadavani
  - it
depth: zaklad
slide_use: true
web_use: true
checklist_use: true
legal_refs:
  - "[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 4 Povinné pořizování a udržování informačního modelu stavby|§ 4 Povinné pořizování a udržování IMS]]"
  - "[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 6 Obsah informačního modelu stavby|§ 6 Obsah IMS]]"
  - "[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 7 Vybrané sady informací|§ 7 Vybrané sady informací]]"
  - "[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 8 Datový standard stavby|§ 8 Datový standard stavby]]"
  - "[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 9 Společné datové prostředí|§ 9 Společné datové prostředí]]"
  - "[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 17 Zmocňovací ustanovení|§ 17 Zmocňovací ustanovení]]"
source_refs:
  - "00_ZADANI_A_STRUKTURA_WORKSHOPU.md"
  - "[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 4 (Povinné pořizování a udržování informačního modelu stavby)|důvodová zpráva k § 4]]"
  - "[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 6 (Obsah informačního modelu stavby)|důvodová zpráva k § 6]]"
  - "[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 7 (Vybrané sady informací)|důvodová zpráva k § 7]]"
  - "[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 8 (Datový standard stavby)|důvodová zpráva k § 8]]"
  - "[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 9 (Společné datové prostředí)|důvodová zpráva k § 9]]"
  - "[[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 17 (Zmocňovací ustanovení)|důvodová zpráva k § 17]]"
  - "Podklady/SC_5_6_Katalog_cílů_metody_BIM.pdf"
status: draft
---

# Společné datové prostředí, nástroje a technologie

## 1. Hlavní sdělení

- Společné datové prostředí má podporovat řízenou správu, sdílení, kontrolu a předávání informací, ne jen ukládání souborů.

## 2. Praktická otázka

Máme prostředí, nástroje a procesy pro dohledatelnou správu informací?

## 3. Jednoduché vysvětlení pro workshop

[[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#e) společným datovým prostředím soubor nástrojů a požadavků, prostřednictvím kterých se uchovává, spravuje a sdílí obsah informačního modelu stavby nebo jeho části.|Společné datové prostředí]] není dokumentové úložiště ani síťová složka. Je to soubor nástrojů, požadavků a procesů pro řízenou správu informací — výklad v [[02_zakladni-pojmy-ims-dims-dss-cde-kontejner|základní pojmy]].

Workshop neřeší konkrétní software. Ptá se, zda organizace má prostředí a procesy, které podporují schvalování, verzování, auditní stopu a předávání IMS nebo jeho částí.

## 4. Příklad z praxe

### Typická situace

Organizace sdílí podklady k zakázce ve složce na síti nebo v e-mailech. Po dokončení stavby projektový tým rozpustí a provoz dostane USB disk s PDF soubory. Za půl roku nikdo neví, která verze výkresu platí a kdo ji naposledy schválil. Digitální prostředí sloužilo jen po dobu stavby — pak informace „zmizely“ z každodenní práce.

### Jak to vypadá, když je to lépe

- Je jasné, kde je platná verze informace a kdo ji schválil.
- Předání do provozu není jednorázové — data zůstávají dohledatelná.
- Provoz ví, kam se obrátit, když potřebuje údaj o stavbě.
- Rozhodnutí a změny lze zpětně dohledat.

### Otázka pro diskusi

Kde dnes u nás končí informace o stavbě — a kdo k nim má přístup po předání?

### Zdroj a doplnění

- Interpretace podle katalogu BIM, cíl A1 (tradiční přístupy — e-maily, síťové složky, dočasné úložiště).
- `Podklady/Teoretické principy společného datového prostředí CDE.pdf` (extrakce: `04_assets/exports/pdf_cde_principy_extract.txt`).
- TODO: doplnit příklad z praxe Controlis.

## 5. Právní opora

- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(2) Povinná osoba pořizuje a udržuje informační model stavby ve společném datovém prostředí, pokud tento zákon dále nestanoví jinak.|§ 4 odst. 2]] — IMS ve CDE.
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#§ 9 Společné datové prostředí|§ 9]] — požadavky na CDE:
  - [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#a) správou informací o stavbě standardizované postupy pořizování, poskytování, udržování, využívaní a uchovávání informačního modelu stavby,|správa informací]], transakční protokoly chráněné proti zpětným změnám;
  - [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#b) výběr a předání informačního modelu stavby nebo jeho části prostřednictvím rozhraní pro programování aplikací.|předání IMS prostřednictvím API]].
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(1) Digitální model stavby se pořizuje elektronicky v otevřeném strojově čitelném formátu v jednotném datovém standardu stavby.|§ 8 odst. 1]] — otevřený formát a DSS.
- [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(4) Podrobné požadavky na společné datové prostředí stanoví prováděcí právní předpis.|§ 9 odst. 4]] — detail ve vyhlášce (ve vývoji).
- Důvodová zpráva: [[Důvodová zpráva k části první - Zákon o správě informací o stavbě a vystavěném prostředí#K § 9 (Společné datové prostředí)|důvodová zpráva k § 9]] (CDE zahrnuje pravidla komunikace a protokoly, ne jen DMS).
- Interpretace / doporučení: CDE jako soubor provázaných nástrojů a workflow — katalog BIM, cíl A1 a krok 2.

## 6. Co musí mít organizace zajištěno

- přehled nástrojů tvořících společné datové prostředí (projektové i provozní);
- role a oprávnění v CDE a u informačních kontejnerů;
- workflow pro schvalování, předávání a změny;
- verzování a pravidlo platné verze informací;
- transakční protokoly a auditní stopu rozhodnutí;
- proces předávání IMS nebo jeho částí (včetně API tam, kde je to relevantní);
- návaznost na další systémy — GIS, CAFM, správa majetku, ERP;
- zajištění bezpečnosti a výjimky pro utajované informace podle [[Zákon o správě informací o stavbě a vystavěném prostředí a o změně některých dalších zákonů#(3) Pokud je součástí informačního modelu stavby nebo jeho části utajovaná informace podle jiného právního předpisu, nemusí být součástí společného datového prostředí, pokud by takovým postupem mohlo dojít k porušení právních předpisů vztahujících se k ochraně utajovaných informací.|§ 9 odst. 3]].

## 7. Jak se pozná připravenost

- organizace ví, jaké nástroje tvoří její CDE a kdo je spravuje;
- nástroje podporují řízené procesy, ne jen ukládání souborů;
- je jasné, kdo má jaký přístup a kdo schvaluje;
- je zajištěna dohledatelnost verzí, rozhodnutí a předání;
- CDE je propojené s reálným chodem projektů a předáním do provozu;
- existuje plán napojení na provozní systémy.

## 8. Typická rizika

- CDE je chápáno jen jako sdílený disk nebo dokumentové úložiště.
- Projektové CDE končí po dokončení stavby — data se nepropisují do provozu.
- Chybí auditní stopa — nelze doložit, kdo co schválil a kdy.
- IT pořídí nástroj, ale nikdo nenastaví workflow a pravidla.
- Každý projekt používá jiné CDE dodavatele bez jednotného přístupu zadavatele.

## 9. Kontrolní otázky pro workshop

- Jaké nástroje dnes tvoří naše společné datové prostředí?
- Umíme v nich dohledat platnou verzi informace a historii schválení?
- Jak předáváme informace mezi zadavatelem a dodavatelem — a pak do provozu?
- Máme napojení na GIS, CAFM nebo jiné provozní systémy?
- Co se stane s daty po skončení projektu?

## 10. Semaforové hodnocení

- Zelená: CDE, nástroje a procesy jsou nastavené, používané a propojené s provozem.
- Oranžová: Máme nástroje, ale procesy nejsou jednotné nebo chybí auditní stopa.
- Červená: CDE není zajištěné nebo je chápáno jen jako úložiště.

## 11. Poznámky pro řečníka

Neotevírat debatu o konkrétních produktech. Ptát se: „Kde dnes najdu platnou verzi podkladů pro schválení?“ Pokud odpověď je e-mail nebo SharePoint bez pravidel, diskutovat proces, ne technologii. Katalog BIM — riziko „dočasného úložiště“ místo CDE napříč životním cyklem.

## 12. Snímky prezentace

### Snímek 1 – Oblast 5.5: Společné datové prostředí a technologie
- Máme prostředí, nástroje a procesy pro dohledatelnou správu informací — ne jen úložiště?
- Co musí být zajištěno: CDE s řízeným sdílením, verzováním, schvalováním a auditní stopou; propojení s provozními systémy
- Kontrolní otázka: Kde dnes u nás končí informace o stavbě — a kdo k nim má přístup po předání?

#### Poznámky

- CDE ≠ sdílená síťová složka ani e-mail. Zákon v § 9 vyžaduje CDE s konkrétními funkcemi: transakční protokoly, řízené sdílení, předání IMS.
- Klíčový test: umíme dohledat platnou verzi informace a historii schválení?
- Semafor: zelená = CDE s řízenou správou, propojeno s provozem; oranžová = nástroje existují, ale bez řízení; červená = sdílení e-mailem nebo síťovými složkami.
- Zeptat se: „Kde dnes u vás končí informace o stavbě — a kdo k nim má přístup po předání do provozu?"
- *Čas: ~3 min | Povinný*

### Snímek 2 – Příklad z praxe: CDE a technologie
- Podklady sdíleny e-mailem a ve složce na síti
- Po dokončení stavby provoz dostane USB disk s PDF — data „zmizí" z běžné práce
- Za půl roku nikdo neví, která verze výkresu platí a kdo ji schválil
- **Lépe:** platná verze dohledatelná, předání trvalé, provoz má přístup
- **Otázka:** Kde dnes u vás leží informace o poslední dokončené stavbě?

#### Poznámky

- CDE není jen nástroj na dobu projektu — musí sloužit i po předání do provozu.
- Zákon vyžaduje, aby CDE umožňovalo transakční protokoly a předání IMS nebo jeho části (§ 9 odst. 2).
- *Čas: ~2 min | Povinný*

## 13. Detail pro web
