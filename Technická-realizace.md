# Členění produktu

Produkt je členěn na dvě hlavní části.

## Uživatelské rozhraní

### Programovací jazyk a technologie

Tato část programu bude vyvíjena v jazyce C# za použití technologie WPF pro uživatelské rozhraní. Výsledek bude dimenzován pro běh na .NET Frameworku verze 4.0 a vyšší.

### Popis

Grafické uživatelské rozhraní bude sloužit jako hlavní prostředí pro editaci a návrh posloupnosti obrázků. Proto je nutné aby obsahovalo knihovnu načtených (dostupných) obrázků, které budou sloužit jako dílčí elementy. Dále bude obstarávat práci s klíčovými snímky, možnost interpolace mezi nimi, možnost extrapolace doplňku a další nástroje pro správu klíčových snímků a operací, které se mají provádět.

Rozpracovanou práci bude možné uložit do souboru na disk tak, aby ji bylo možné kdykoliv znovu načíst. Pro ukládání bude použit standard XML. Při ukládání se bude program pokoušet odvodit relativní cestu k souborům obrázků, aby umožnil snadnou přenositelnost na jinou pracovní stanici.

## Podpůrná knihovna

### Programovací jazyk a technologie

Tato část programu bude vyvíjena v programovacím jazyce C++. Jako knihovna pro načtení a zpracování obrázků bude použita ImageMagick společně s rozhraním Magick++.

### Popis

Podpůrná knihovna bude sloužit jako obalová knihovna nad použitou ImageMagick. Bude obstarávat ty části, které budou obnášet výkonnostní rizika, a je tedy nevhodné je provádět v kódu rozhraní. Těmito částmi se rozumí zpracování obrázků, kdy je možné, že bude vstupovat obrázek ve velkém rozlišení, tedy s velikostí v řádu stovek megabajtů, případně jednotek gigabajtů. 