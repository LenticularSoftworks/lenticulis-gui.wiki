# Dokument specifikace požadavků

### Tým

Název: Lenticular Softworks

Členové:

* Martin Úbl (vedoucí týmu) - ublm@students.zcu.cz
* Tomáš Kleisner - kleisnet@students.zcu.cz
* David Herman - herman@students.zcu.cz
* Ondřej Pova - povao@students.zcu.cz
* Václav Pelc - pelcv@students.zcu.cz

### Verze dokumentu

5.3.2015 - verze 1.0 - Základní stanovení specifikace - Autoři: Václav Pelc, Ondřej Pova

# Obsah

TODO

# 1. Úvod

## 1.1 Předmět specifikace
Cílem programu bude načítání obrázků ve formátu BMP, JPG, PNG(s podporou průhlednosti), TIF, PSD(s podporou vrstev) a případně další formáty, zpřístupnění uživateli, který s nimi bude moci v jednoduchém editoru obrázků pracovat a připravovat pro výstup. Ten bude sloužit jako vstup programu vyvíjeného jiným týmem, který ho připraví pro samotný lentikulární tisk.
## 1.2 Typografické konvence
Tato varianta dokumentu, umístěná na wiki systému GitHub, podléhá standardnímu formátování Markdown.
## 1.3 Cílové publikum, návod ke čtení
Primárně je specifikace určena zadavateli projektu a vývojářům.Slouží k vymezení funkcí a rozsahu projektu.
Kapitola 2 se zabývá obecným stavem před počátkem samotného vývoje, konkrétně předpoklady a funkcionalitou, která byla popsána zadavatelem jako požadavek. Kapitola 3 poté seskupuje požadavky do celků, a v rámci nich je popsáno požadované chování. Kapitola 4 obsahuje popis technických požadavků a závislostí na běhovém prostředí. Kapitola 5 poté popisuje požadavky dodatečné, tedy požadavky na výkon stroje, bezpečnost dat a další. Kapitola 6 obsahuje ostatní požadavky, které se nehodí do žádné předchozí kategorie.
## 1.4 Rozsah projektu
Účelem výsledného programu bude podle zvoleného typu lentikulárního obrázku (flip, animace, 2D/3D, obecný) a pomocí jednoduchého grafického editoru zpřístupnit tvorbu posloupnosti obrázků takovou, aby bylo možné výstup použít pro lentikulární tisk. Tento produkt má za účel usnadnit celý proces přípravy. Doposud příprava obrázků probíhala v nástrojích, které pro to nebyly určeny, a tedy byla pracná a často neposkytovala výsledky příliš uspokojivé.
Projekt nemá vztah k firemním cílům a vizím. Výsledný produkt bude určen pro pracovníky a studenty Fakulty designu a umění.
## 1.5 Odkazy
P.Lobaz,3Dfotografie a alternativní techniky ve fotografii, [http://www.kiv.zcu.cz/~lobaz/uf3d/04_multiview/prednaska04.html](http://www.kiv.zcu.cz/~lobaz/uf3d/04_multiview/prednaska04.html)

# 2. Obecný popis
## 2.1 Kontext systému
Vytvářený software nenavazuje na žádné předchozí aplikace nebo produkty, pouze má za cíl usnadnit tvorbu poskytnutím specializovaného prostředí, jehož dosavadní absence se musí suplovat složitými postupy v nástrojích Adobe Photoshop a Adobe AfterEffects.
## 2.2 Funkce produktu
* Volba přednastavených typů lentikulárního obrázku (flip, animace, 2D/3D, obecný)
* Import obrázku do knihovny v projektu (formáty BMP, JPG, PNG(s podporou průhlednosti), TIF, PSD (s podporou vrstev))
* Zjištění parametrů načtených obrázků(barevný model, počet bitů na barevný kanál, rozlišení obrázku DPI/DPCM, rozměry)
* Uložení rozpracované práce do souboru (obrázky, klíčové snímky, operace, vrstvy a složky vrstev), a možnost kdykoliv práci z tohoto souboru obnovit
* Vkládání obrázků (elementů) na plátno do vrstev
* Přehledná správa vrstev, které představují jednotlivé objekty na plátně
* Možnost vrstvy seskupit do složek
* Jednoduchá nabídka funkcí (transformace)
* Elementární operace s obrázky (posun, rotace a škálování)
* Podrobnější nastavení animace (klíčové snímky)
* Interpolace a extrapolace mezi klíčovými snímky (lineárně, kvadraticky, goniometricky a další zabudované)
* Export obrázku (BMP, JPG, PNG (s podporou průhlednosti), TIF) s umožněním zadání parametrů formátu
* Volba výstupního DPI, případně absolutních rozměrů obrázku
* Detekce neplatných vstupů s jednoduchou nápovědou

## 2.3 Třídy uživatelů
Primárně najde program uplatnění v řadách zaměstnanců a studentů Fakulty designu a umění. Koncoví uživatelé (studenti, profesoři, atd.) musí být předem seznámeni se základní problematikou lentikulárních obrázků. 
## 2.4 Provozní prostředí
Program poběží na platformě .NET, primárně pak na operačním systému Windows. Verze operačního systému Windows by měla podporovat .NET Framework verze 4, tedy Windows XP a vyšší. Výsledný program bude připraven ve dvou variantách a to 32 bitové a 64 bitové.
## 2.5 Omezení návrhu a implementace
Vývojáři jsou omezeni pouze možností platformy .NETa výčtem OS na kterých lze provozovat plnohodnotný .NET Framework ve verzi 4 a vyšší.
## 2.6 Uživatelská dokumentace
Bude poskytnuta uživatelská příručka (dokument PDF), která bude velmi podrobná a srozumitelná pro studenty Fakulty designu a umění. Bude obsahovat popis jednotlivých částí uživatelského rozhraní, ukázky práce s nimi a několik základních tutoriálů.
## 2.7 Předpoklady a závislosti
Vývoj softwaru je závislý pouze na dohodě s druhým týmem, který vyvíjí nástroj pro druhou část zpracování lentikulárních obrázků. Dohoda spočívá ve volbě grafické knihovny kvůli jednotnému zpracování.

# 3. Funkce systému
## 3.1 Práce s obrázky
### 3.1.1 Popis a priorita
Načtení zvolených obrázků do knihovny a analýza podle zvoleného nastavení. Obrázky uživatel uspořádá na pracovní plochu, která bude sloužit jako tzv. plátno pro další manipulaci s obrázky (editor). Na pracovní ploše si uživatel určí klíčové snímky a případné transformace v nich (i jejich přidávání/odebírání).
Obrázky, které budou přetaženy na plátno, budou tvořit takzvané vrstvy. S nimi pak lze manipulovat nezávisle, případně bude možné seskupit je do organizačních jednotek zvaných složky. Po seskupení bude možné definovat transformaci pro celou složku.
Této funkci je přiřazena nejvyšší priorita.
### 3.1.2 Události a odpovědi
Při zahájení projektu uživatel vybere parametry požadovaného výstupu, jako je například orientace lentikulí (vertikální, horizontální, obecný úhel), počet čoček na palec (LPI), počet výsledných obrázků v sekvenci a další.Po zvolení parametrů program zpřístupní načítání jednotlivých obrázků do obrazové knihovny.
Přetažením načteného obrázku z knihovny na plátno bude vytvořena vrstva. Vrstvu lze po plátně posouvat, rotovat ji, škálovat. Všechny tyto funkce budou dostupné z nabídky nástrojů.
### 3.1.3 Funkční požadavky
POŽADAVEK-1: Program umožní načtení obrázků ve formátu BMP, JPG, PNG, TIF, PSD do knihovny v programu. V případě nepodporovaného formátu zobrazí chybovou hlášku.
	
POŽADAVEK-2: Program umožní přetahování obrázků na pracovní plátno, tvorbu vrstev a organizaci vrstev do složek.
	
POŽADAVEK-3: Program poskytnemožnost obrázky posouvat, rotovat a měnit jejich velikost.
	
POŽADAVEK-4: Program umožní určit klíčové snímky, a obyčejné snímky mezi nimi dopočítávat (interpolace), umožní i dopočítávání snímků mimo jejich rozsah (extrapolace). Dále umožní volbu vzorce interpolace/extrapolace (lineární, kvadratický nebo goniometrický vzorec, případně další)

## 3.2 Ukládání a načítání rozdělané práce
### 3.2.1 Popis a priorita
Program umožní uložení rozpracované práce do souboru, odkud bude možné ji kdykoliv načíst. Při ukládání se bude snažit odvodit relativní cesty k souborům obrázků, aby bylo možné práci snadno přenést na jinou pracovní stanici. Uložením projektu se rozumí přenesení aktuálního stavu práce do souboru tak, aby bylo možné kdykoliv tento stav obnovit.
Této funkci je přiřazena středně vysoká priorita.
### 3.2.2 Události a odpovědi
Při volbě uložit projekt je uživateli nabídnuta možnost zvolit cestu, kam má být uložen. Po potvrzení je ověřeno, zdali se jedná o platnou cestu, případně zdali soubor s takovým názvem již existuje. V obou případech je uživatel upozorněn.
Při volbě načtení projektu je v případě nějaké rozpracované práce uživatel upozorněn na skutečnost, že jeho dosavadní práce bude ztracena. Při potvrzení bude uživatel vybídnut k zadání cesty k souboru, jež chce načíst. Po zvolení je ověřena platnost cesty. Také je zkontrolována integrita, formát souboru projektu a přítomnost všech obrázků, které byly v projektu použity. Pokud nějaký z obrázků chybí, je uživatel na tuto skutečnost upozorněn, a tyto obrázky nebudou načteny.
### 3.2.3 Funkční požadavky

POŽADAVEK-1: Program umožní uložení projektu do souboru, přičemž bude kontrolovat, jestli je požadovaná cesta platná, a zdali takový soubor již neexistuje. V obou případech upozorní uživatele.

POŽADAVEK-2: Program umožní načtení souboru projektu z uživatelem zadané cesty. Při načtení bude kontrolovat, zdali soubor existuje, zdali má platnou strukturu a odpovídá formátu. Dále bude kontrolovat přítomnost a dostupnost obrázků použitých v rámci projektu. Na případné chyby (chybějící soubory obrázku, neplatný formát uloženého projektu, a další) uživatele upozorní.

## 3.3 Export návrhu
### 3.3.1 Popis a priorita
Na konci návrhu bude mít uživatel možnost svou práci převést na požadovaný výstup, kterým je posloupnost obrázků určená k dalšímu zpracování jiným nástrojem. Při exportu je také zobrazeno dialogové okno s potvrzením všech parametrů projektu. 
Této funkci je přiřazena vysoká priorita.
### 3.3.2 Události a odpovědi
Při volbě "Exportovat" je uživatel požádán o potvrzení parametrů projektu, a o zadání cesty, kam chce výstup uložit. Program zkontroluje, jestli je cesta platná, a v případě, že ano, provede požadovanou akci. Je zobrazen i průběh ukládání v podobě progress baru.
### 3.3.3 Funkční požadavky

POŽADAVEK-1: Program umožní exportovat připravenou práci do posloupnosti obrázků na zadané umístění. Pokud umístění není platné, je uživatel upozorněn.

POŽADAVEK-2: Program zobrazuje při procesu exportování průběh v podobě progress baru. Ten je po dokončení požadavku skryt, a uživateli je zobrazena hláška o výsledku exportu (úspěch / neúspěch s popisem chyby)

# 4. Požadavky na vnější rozhraní
## 4.1 Uživatelská rozhraní
Program bude respektovat hlediska návrhu dle WPF, a možnosti komponent, které poskytuje. Výsledný typografický vzhled bude záviset na nastavení písma operačního systému. V programu bude možné využívat klávesových zkratek, které budou přiřazeny každému důležitému příkazu. Také bude možné vybrat lokalizaci uživatelského rozhraní z hlavního menu. Dostupná bude lokalizace do češtiny a angličtiny.
## 4.2 Hardwarová rozhraní
Program souvisí s externím hardwarem pouze nepřímo, slouží jen pro přípravu obrázků, které poté musí projít druhou fází zpracování, a až poté je využit externí hardware (tiskárna).
## 4.3 Softwarová rozhraní
Program bude využívat platformu.NET Framework verze 4, která bude obstarávat veškerou komunikaci s operačním systémem a jeho komponentami. K vlastnímu programu bude přibalena ještě souběžně vyvíjená knihovna, jejíž varianta se bude lišit podle architektury konkrétního zařízení. Bude ale poskytnuta ve variantách takových, aby pokryla všechny potenciální uživatele.
## 4.4 Komunikační rozhraní
Tento program nebude využívat žádné softwarové komunikační rozhraní.

# 5. Další parametrické (mimofunkční) požadavky
## 5.1 Výkonnostní požadavky
Nutnou podmínkou je mít nainstalované běhové prostředí platformy .NET, tedy .NET Framework verze 4 a vyšší. S tím je spjatá nutnost provozovat software na operačním systému Windows, minimálně ve verzi Windows XP s nainstalovaným Service Packem 3.
Pro zpracování menšího množství jednodušších obrázků v nižší kvalitě a rozlišení bude postačovat procesor Intel Pentium 4 s taktovací frekvencí 1,5 GHz a vyšší (nebo ekvivalentní) a alespoň 256 MB dostupné operační paměti (nezahrnuje požadavky operačního systému).
Pro zpracování většího množství obrázků, případně zpracování velkých obrázků s vysokou kvalitou je nutné vlastnit procesor vybavený alespoň dvěma fyzickými jádry, tedy Intel Core 2 Duo s frekvencí nejméně 2 GHz (nebo ekvivalentní) a operační paměť o velikosti nejméně 4 GB (nezahrnuje požadavky operačního systému).
## 5.2 Bezpečnostní požadavky
Jediné potenciální riziko bude spočívat v autorských právech importovaných obrázků, za které nepřebíráme zodpovědnost. Jiná bezpečnostní opatření není třeba učinit.
## 5.3 Kvalitativní parametry
Program musí být velmi snadný na ovládání a musí poskytovat náležitě jednoduché uživatelské rozhraní. Není vhodné zavádět nestandardní postupy. Všechny prvky rozhraní musí mít přesně definovaný účel.
K programu musí být dodána kvalitní a srozumitelná uživatelská příručka, pomocí níž by se byl schopen nezasvěcený člověk naučit ovládat program snadno a rychle.

# 6. Ostatní požadavky
Program bude lokalizován do češtiny a angličtiny. Výchozím jazykem bude čeština. Program bude vyvíjen otevřeně pod licencí GNU GPL v3.0.

# Dodatek A: Slovníček
GUI	-	graphical user interface - grafické uživatelské rozhraní

LPI	-	lenses per inch - počet čoček na palec

OS	-	operační systém

DPI	-	dots per inch - počet bodů na palec

DPCM	-	dots per centimeter - počet bodů na centimetr

WPF          -	Windows Presentation Foundation - systém pro design a provoz uživatelského rozhraní

GNU GPL -	GNU General Public License - varianta licence pro produkty s otevřeným zdrojovým kódem

# Dodatek B: Analytické modely

# Dodatek C: Seznam úkolů
1. Je třeba vyřešit a schválit návrh GUI.
