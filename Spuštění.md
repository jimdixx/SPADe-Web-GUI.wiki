_Aktuální k 20.5.2023_

# Spuštění aplikace SPADe

## Postup spuštění mino IDE

* XAMPP (pro MySQL)
* MS SQL Server (Developer)
* SQL Server Management Studio
* SQL Server Configuration Manager
* Maven

**1. Spustit a nakonfigurovat MySQL databázi**

* viz [Spuštění a konfigurace MySQL databáze](#Spuštění-a-konfigurace-MySQL-databáze)

**2. Spustit a nakonfigurovat MS SQL databázi**

* viz [Spuštění a konfigurace MS SQL databáze](#Spuštění-a-konfigurace-MS-SQL-databáze)

**3. Upravit konfiguraci aplikace**

* V souboru _src/main/resources/application.properties_
   * Nastavit příslušné _spring.datasource.username_ a _spring.datasource.password_ pro MySQL databázi
   * Nastavit příslušné _spring.second-datasource.username_ a _spring.second-datasource.password_ pro MS SQL databázi
   * Nastavit _account.user.name_ a _account.user.password_ (pro původní verzi SPADe)
   * Přidat řádku: _DATA_PATH=data/_

**4. Spustit aplikaci**

* V každém kořenovém adresáři všech služeb je build.bat skript, který vytvoří distribuční verze služby. Poté tyto služby jsou automaticky spuštěny. 
* SPADe bude spuštěno na portu 8080

Po úspěšném nastartování všech tří služeb (SPADe, Auth a SPAWn) je aplikace dostupná na portu 3000 na localhostu.

## Postup spuštění v IDE

### Potřebné nástroje

* IntelliJ IDEA
* XAMPP (pro MySQL)
* MS SQL Server (Developer)
* SQL Server Management Studio
* SQL Server Configuration Manager

**1. Spustit a nakonfigurovat MySQL databázi**

* viz [Spuštění a konfigurace MySQL databáze](#Spuštění-a-konfigurace-MySQL-databáze)

**2. Spustit a nakonfigurovat MS SQL databázi**

* viz [Spuštění a konfigurace MS SQL databáze](#Spuštění-a-konfigurace-MS-SQL-databáze)

**3. Upravit konfiguraci aplikace**

* V souboru _src/main/resources/application.properties_
   * Nastavit příslušné _spring.datasource.username_ a _spring.datasource.password_ pro MySQL databázi
   * Nastavit příslušné _spring.second-datasource.username_ a _spring.second-datasource.password_ pro MS SQL databázi
   * Nastavit _account.user.name_ a _account.user.password_ (pro původní verzi SPADe)
   * Přidat řádku: _DATA_PATH=data/_

**4. Otevřít projekt v IDE (IntelliJ IDEA) a spustit**

**5. Aplikace běží na portu 8080 (není-li nastaveno jinak)**

## Spuštění a konfigurace MySQL databáze

**1. Nainstalovat XAMPP (pokud již nemáte)**

* [Stažení](https://www.apachefriends.org/)
* Při instalaci zaškrtnout MySQL, případně i phpMyAdmin

**2. Spustit XAMPP**

* Zapnout Apache a MySQL
* MySQL databáze běží na portu 3306

**3. Provést obnovu a konfiguraci databáze**

* Pomocí rozhraní phpMyAdmin (localhost/phpmyadmin/) nebo MySQL Workbench (připojit k localhost:3306)
* Vytvořit databázi s názvem _**spade**_ a charsetem _utf8mb4_general_ci_
* Postupně importovat soubory
   * db/spade/spade.sql
   * db/spade/spade-views.sql
   * db/spade/spade-config.sql
   * (spade-data.sql - neveřejné)


## Spuštění a konfigurace MS SQL databáze

**1. Spustit služby**

* SQL SERVER (MSSQLSERVER)
* SQL SERVER VSS WRITER

**2. Spustit SQL Server Management Studio**

* Přihlásit se (vše nechat defaultně)

**3. Povolit SQL Authentication**

* V Object Explorer kliknout na server pravým -> Properties -> Security tab -> Server Authentication nastavit na SQL Server and Windows Authentication mode

**4. Vytvořit databázi**

* V Object Explorer rozkliknout server -> Databases pravým -> New Database
* Název databáze: "_**authspade**_"

**5. Vytvořit uživatele**

* V Object Explorer rozklinout server -> Security -> Logins pravým -> New Login
* Nastavit Login name na "test"
* Vybrat SQL Server Authentication a nastavit libovolné password
* Odkliknout Enforce pwd policy, Enforce pwd expiration i User must...
* Default database: authspade

**6. Vytvořit tabulky**

* V databázi spustit skripty
   * db/spawn/db.app_metadata_createTable.sql
   * db/spawn/db.spawn_createUsersTable.sql
   * db/spawn/spade-configurations.sql

**7. Nakonfigurovat server**

* Spustit SQL Server Configuration Manager
* SQL Server Network Configuration -> Protocols ...
* TCP/IP nastavit na Enabled
* Rozkliknout TCP/IP -> IP Addresses -> Dole u IPAll nastavit port na 1433




