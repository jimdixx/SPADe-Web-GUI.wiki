_Aktuální k 20.5.2023_

# Spuštění aplikace SPADe

## Potřebné nástroje

* IntelliJ IDEA
* XAMPP (pro MySQL)
* MS SQL Server

## Postup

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

TODO

## Spuštění a konfigurace MS SQL databáze

TODO

