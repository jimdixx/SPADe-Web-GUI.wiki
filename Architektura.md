# Rozdělení aplikace ve v2

* V rámci v1 (verze 1) SPADe je aplikace de facto monolitem. Tedy není zde oddělen backend of frontendu "tlustou" čarou.
* Překlápění aplikace do v2 (verze 2) oddělí frontend od backendu (alespoň dvě nezávislé aplikace). Spring aplikace bude pouze množina RESTful API (controllery, services), která bude posílat data ve formátu JSON klientské aplikaci (React JS), která je následně vykreslí.

```
------------     response: 200, {users:[uzivatele]} ------------
|            | <---------------------------------   |            |                                 
| REACT JS   | --------------------------------- >  | SPRING     |
|            |   requst: localhost/v2/users         |            |
  ------------                                        ------------
```

# HTTP návratové hodnoty

### v2/user/register

* 201 pro úspěšné zaregistrování
* 400 pro informování o existenci uživatele se stejným jménem.
* 400 pro informování o nevalidních hodnotách, které uživatel zadal do registračního formuláře.
   * Formulář je ošetřen nejen na úrovni serveru, ale i na úrovni klienta pomocí JS validační metodiky, nicméně to není neprůstřelné a pokud to náhodou projde až na server, uživatel to pěkně schytá :)
* 500 pro generickou chybu.
* 503 pro informování o jiné generické chybě.
   * 500 i 503 budou nadále rozpadlé na menší podchyby v průběhu dalších iterací

### v2/user/login

* 200 pro úspěšné přihlášení. V takovém případě je zaslán uživateli i JWT token vygenerován autentizační aplikací
* 401 pro neúspěšné přihlášení. Uživatel je informován, že nemohl být přihlášen.

### v2/user/logout

* 200 pro úspěšné odhlášení. Uživatel v takovém případě
* chybové err kódy budou ještě dodefinovány

# Komunikace s autentizační aplikací 

* Všechny konkrétní implementace spravující komunikaci (filtrování requestů a autentizaci) jsou umístěny v package **v2/security**
* Ve SPADe aplikaci byla implementována (dle patřičných návodů) speciální konfigurační třída, u které se pomocí anotace zapnula autentikace veškerých requestů přicházejících na SPADe aplikace z webové aplikace SPAWn.
* **První kritický bod**: implementována třída WebSecurityConfig, která dědí od Spring Boot třídy WebSecurityConfigurerAdapter, jenž nutí implementaci _config_ metody, ve které se zapíná základní nastavení autentizačních praktik.
* **Druhý kritický bod**: Při definování config metody z předchozího bodu bylo nutné vytvořit třídu, která dělá samotný "router" z předchozího nakonfigurování adapteru. Tato třída dělající samotný router se jmenuje _JwtAuthenticationFilter.java_ a dědí od třídy _OncePerRequest_, což má za úkol zajistit idempotentnost, jinými slovy: pokud by se stalo, že by více vláken zaslalo jeden a ten samý request ze strany SPAWn, tak se vykoná pouze jednou. Zde je implementována metoda doInternalFilter, ve kterém odchytáváme všechny requesty. U těchto requestů kontrolujeme autentizaci (zda na to má uživatel právo) zasláním requestu s JWT tokenem extrahovaným z hlavičky od uživatele na autentikační aplikaci. Více informací je v další kapitole u Autentikační aplikace.
* SPADe pro kontrolování autentizace zasílá s každým (autentizovaným) requestem žádost na REST API endpoind auth aplikace localhost:<PORT>/authenticate s přiloženým JWT tokenem.