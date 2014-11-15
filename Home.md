# Cíle projektu
Integrační projekty často řeší velice podobné problémy (ať už technologicky nebo procesně), a proto je vhodné mít nějaký společný základ, který bude obsahovat společné věci, které nebude muset každý projekt řešit vzlášť. Cíle tohoto frameworku lze shrnout těmito body:
* snížit náklady při vývoji nových integračních řešení
* snaha o implementaci a zapouzdření best-practices
* urychlení vývoje tím, že řada věcí je již implementovaná
* sdílení a šíření znalostí z realizace integračních projektů
* podpora pro prodejní aktivity firmy

# Přehled funkcionality
CleverBus pomáhá v těchto oblastech implementace integračních projektů:
![](https://github.com/integram/cleverbus/wiki/images/cbus1.png)

## Zpracování asynchronních zpráv
Zpracování asynchronních zpráv je specifické tím, že pokud odesílajícímu systému potvrdíme přijetí této zpravy, pak se zaručujeme o její zpracování. Samotné zpracování může skončit úspěchem nebo úspěchem až při několikátém pokusu a nebo i neúspěchem. Výsledek zpracování je potřeba sdělit volajícímu systému.
Zprávy ke zpracování je nutné mít někde uložené a připravené k opětovnému znovu-zpracování. V průběhu zpracování zprávy se volají postupně jednotlivé externí systémy a před každým takovým voláním je nutné zjistit, zda již daný systém nebyl pro danou konkrétní zprávu již volán, protože pokud se zpráva zpracovává opakovaně, pak je nutné zaručit, že jeden externé systém je volán právě jednou pro danou zprávu. 
Kromě jiného je nutné i kontrolovat zastaralé zprávy či volání externích systémů - pokud budou na vstupu dvě zprávy, které mění stejný objekt (např. aktualizace zákazníka), tak vždy musím dát přednost zprávě s novějším datumem, protože poslední zpráva obsahuje právě ty aktuální data.
Zpracování některých asynchronních zpráv je natolik složité, že je vhodné danou zprávu rozdělit na několik dílčích zpráv a ty zpracovat odděleně (koncept parent-child). I pro tento koncept je připravena v CleverBusu podpora.
Někdy je potřeba kontrolovat souběžně zpracovávané zprávy, které mění stejný cílový objekt.

## Podpora práce administrátora
Integrační řešení nasazené u zákazníka vyžaduje pravidelné sledování a občasné manuální zásahy do zpracování asynchronních zpráv. CleverBus se snaží v tomto ohledu administrátora maximálně podpořit - webová část frameworku obsahuje základní funkce pro monitoring integračního řešení a pro manipulaci se zprávami.

## Podpora logování
Tento bod souvisí s předchozím bodem - často je nutné dohledávat v logu informace ke zpracování určité zprávy nebo dokonce celého procesu (např. proces založení nového zákazníka se skládá ze založení účtu a fakturační jednotky). Každý logovací záznam obsahuje potřebné informace pro dohledání těchto informací.

## Throttling - kontrola počtu vstupních volání 
Je potřeba počítat s nekalými úmysly a zamezit případným DoS útokům, které výrazně omezují výkonnost celého systému. CleverBus nabízí možnost nastavení počtu zpráv za určité období a pokud dojde k překročení této hranice, tak potom dojde k omezení vstupních volání po určitou dobu.

**Kromě těchto uvedených funkcionalit je vhodné uvést následující vlastnosti CleverBus řešení:**
* kvalitní zdrojový kód včetně unit testů
* využití oblíbených a rozšířených knihoven
* neutrální k výběru konkrétní databáze (pozn. v současné době jsou zprávy ukládány do databáze, počítá se i s variantou JMS)
* vyzkoušené řešení z již realizovaných integračních projektů

Podívejte se na přehled hlavních rozšíření CleverBusu.

# Technologie
CleverBus framework tvoří Apache Camel a řada dalších populárních a obecně používaných technologií:
* Spring Framework tvoří základní stavební kámen pro konfiguraci aplikace
* Spring Security pro zabezpečení webové admin části a pro zabezpečení komunikace s externími systémy
* Spring Web Services jako hlavní Camel komponenta pro komunikaci pomocí webových služeb
* Hibernate
* PostgreSQL

# Projektové artefakty
JIRA: https://jira.cleverlance.com/jira/browse/CLVBUS  
Aktuální stabilní verze: 1.0 (Release notes)  
Aktuální vývojová verze: 1.1-SNAPSHOT  
Nightly builds: https://hudson2.clance.local/view/CleverBus/job/CleverBus/  