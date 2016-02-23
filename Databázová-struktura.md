Pro ukládání dat bude použita relační databáze, jejíž struktura a úroveň dekompozice vychází ze struktury formuláře pro „Formuláře přístupnosti objektu“ a formátů pro výměnu dat (XML, JSON, CSV). Architektura databáze vychází zejména z požadavků:
* jazyková závislost vybraných textových informací o objektech (aplikace bude obecně připravena pro libovolný počet jazykových mutací),
* plné verzování a sledování vývoje údajů o přístupnosti,
* správa uživatelských rolí vč. sledování akcí spojených se změnami údajů o uživatelích,
* automatická správa metadat (zajištění prostřednictvím databázových triggerů),
* efektivní filtrování z frontendové části a API (indexy pro zrychlení nejčastějších dotazů, plochá struktura údajů zobrazovaných ve frontendové části),
* kontrola kvality (validity) a konzistence vkládaných dat,
* hierarchická struktura objektů (objekt může být součástí jiného objektu),
* dekompozice navázaných dat k hlavnímu záznamu objektu - přílohy formuláře pro rampy, výtahy, plošiny a WC.

Z důvodů výkonnosti a přehlednosti budou oddělena datová schémata pro ukládání veřejných dat (pro frontend a API) a pro ukládání historie verzí jednotlivých záznamů. Pro zajištění datové integrity budou relace provázány prostřednictvím cizích klíčů a dalších omezení zamezujících vznik duplicit. Při editaci veřejných dat proběhne jejich verzování na úrovni databázové procedury nezávisle na vyšších vrstvách aplikace.
Přílohou tohoto dokumentu je relační model ve formě ERD diagramu zachycující strukturu databáze splňující výše uvedené požadavky.

## Konceptuální model 
Abstraktní model struktury pro ukládání jazykově závislých dat s napojením na základní číselníky a s vymezením verzované části datového modelu
![Konceptuální model](https://github.com/Mapybezbarier/mapybezbarier/blob/master/db-scheme/priloha-a-erd-konceptualni-model.png)
## Logický model klíčové části aplikace
Rozpracování konceptuálního modelu; uživatelé; hlavní entita nesoucí data o přístupnosti objektů a její provázání s číselníky, které jsou součástí možností filtrování frontendové části a API; hierarchická struktura objektů.
![Logický model](https://github.com/Mapybezbarier/mapybezbarier/blob/master/db-scheme/priloha-b-erd-logicky-model.png)
## Schéma a číselníky
* [full-scheme.sql](https://github.com/Mapybezbarier/mapybezbarier/blob/master/db-scheme/full-scheme.sql)
* [init-data.sql](https://github.com/Mapybezbarier/mapybezbarier/blob/master/db-scheme/init-data.sql)