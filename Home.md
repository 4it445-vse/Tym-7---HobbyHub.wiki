#How to install and use project

## Předpoklady
1. Stáhněte a nainstalujte [NodeJS](https://nodejs.org/en/download/) - node vytváří vlastní server, není nutný žádný Apache nebo NGINX
3. Volitelně si nainstalujte SourceTree - GUI pro práci s GITem 
2. Naklonujte si repository na localhost

## Spuštění
4. V příkazovém řádku přejděte do složky projektu **/frontend** a **/backend**, a naistalujeme závislosti příkazem **npm install**
5. Ve složce **frontend** stačí potom zavolat příkaz **npm run start** -tento příkaz nám spouští skript v _package.json_ a vytvoří nám virtuální server na portu 3000
6. Ve složce **backend** je to stejné akorát, že rest api běží na portu 3001 a jeho grafické rozhraní je dostupné pod /explorer

## Další věci
* Pokud používáte nějaké **IDE** (vývojové prostředí Atom, PHPStorm, Sublime), které vytváří vlastní metadata k projektu, tyto změny necommitujte a dejte je do **.gitignore**
* Budeme se snažit držet stejný **code guidelines**. Odřádkování - 2 mezery, před závorky a za nimi jedna mezera, chlupaté otevírací závorky na koncích řádků, za čárkou opět jedna mezera.
* V současné době není doděláno automatické vytváření entit v databázi na základě modelů, takže je potřeba si entitu vytvořit sám viz
```
CREATE TABLE `event` (
   `id` int(11) NOT NULL AUTO_INCREMENT,
   `tags` varchar(45) DEFAULT NULL,
   `date` date DEFAULT 

NULL,
   PRIMARY KEY (`id`)
 ) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8;
```
* Pro lokální vývoj je potřeba mít na lokále běžící mysql to lze stáhnout z http://dev.mysql.com/downloads/windows/installer/5.7.html (stačí jen server a případně mysqlworkbench)

* Aby se backend mohl připojit do databáze tak je potřeba v backend/server vytvořit soubor datasources.local.js a vložit do něj údajepro přihlašování do databáze ... příklad souboru datasources.local.js:
```
'use strict';

module.exports = {
  "mysqlds": {
    name: "mysqlds",
    connector: "mysql",
    host: "localhost",
    port: 3306,
    database: "db",
    username: "root",
    password: "heslo"
  }
}
```
s tím, že se předpokládá, že databázi, kterou jste uvedli máte v mysql vytvořenou
```
create database db;
```

* Kvůli rozdílným prostředí (server, local) je potřeba rozlišovat parametry pro frontend (API_BASE_URL atd.), tyto parametry se dají vytvořit jednoduše tak, že se skopíruje ve složce frontend/src soubor parameters.js.example a přejmenuje se na parameters.js (do budoucna pokud se budou přidávat další parametry, tak by měli být v parameters.js.example souboru s hodnotami pro vývoj na lokále.

#How to deploy project

*  Na požadovaném serveru zavoláte příkaz, který stáhne přes **git** mastera projektu do požadované složky
```
git clone <repo url> <clone location>
```
```
git clone https://github.com/4it445-vse/Tym-7---HobbyHub.git slozka_projektu/
```

*  Dále stačí postupovat podle návodu "How to install and use project" akorát je potřeba vytvořit lokální **parametry s hodnotami, které odpovídají nastavení serveru** (backend parametry pro databázi viz email od Heracka; parametry pro frontend API_BASE_URL = '/api/')



