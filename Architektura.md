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