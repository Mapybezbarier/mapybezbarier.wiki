API aplikace slouží k exportu mapových objektů do formátu XML, JSON a CSV. Formát odpovědi API pro jednotlivé formáty je totožný s formátem exportních souborů. Náležitosti jednotlivých formátů jsou specifikovány v samostatných dokumentech v podobě XSD schéma pro XML, JSON Schema pro JSON a mapovaní sloupců pro CSV.
Pro formát RDF je dostupný SPARQL endpoint na adrese http://lod.mapybezbarier.cz/sparql Data jsou dále pravidelně exportována ve formátu Turtle.
Přístup k API je kvótován vůči veřejné IP adrese protistrany a to tak, že se protistrana může dotázat API maximálně každých 10 vteřin. V případě překročení této kvóty je API vrácen HTTP návratový kód 403. Přístup k API není dále nijak řízen a je považován za plně otevřený.
API počítá s implementací jedné metody s možností získání objektů dle následujících kritérií:
* kategorie objektů,
* stupně přístupnosti,
* typu údaje o přístupnosti (profesionální, profesionální, ale zastaralá a komunitní),
* vyššího územně samosprávného celku – regionu,
* města / obce,
* městského obvodu / městské části územně členěného statutárního města.

Metoda pro získání objektů také nabízí možnost omezit objekty na základě data jejich poslední modifikace.
Specifikace metod API je dostupná na adrese http://docs.mapybezbarier.apiary.io