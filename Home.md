---

#  GitHub Wiki – KUSP Games Platform (SZFM_PROJEKT_2)

---

# 1. Welcome – Projekt Áttekintés

A KUSP Games Platform egy **weben elérhető játékkönyvtár**, amelynek célja, hogy a felhasználók:

* regisztráció és bejelentkezés után
* böngészhessenek a játékkatalógusban
* játszhassanak böngészőben futó játékokkal (pl. *Enhanced Google Dino*, *Car Chase*)
* letölthessék a játékok PC-s verzióját
* chatelhessenek más felhasználókkal
* adományokat küldhessenek a fejlesztőknek
* admin jogosultsággal új játékokat adhassanak hozzá a könyvtárhoz

A rendszer teljes egészében **AWS szerveren fut**, webes felület, Java Spring backend és SQL adatbázis támogatással.

A platform hosszú távú célja egy **bővíthető, modern indie játékkönyvtár** felépítése.

---

# 2. Rendszerarchitektúra

A projekt 3 fő komponensből áll:

---

##  2.1 Unity Játékok (Assets/)

* A játékkönyvtár két elkészült Unity játékkal indul:

  * **Autós üldözős játék (NavMesh AI, Car Physics, Chase Logic)**
  * **Fejlesztett Google Dino változat (színes grafika, extra akadályok)**
* A letöltött játékok **Unity nélkül is futtathatók**, standalone build formájában.
* WebGL build is elérhető, így böngészőben is játszhatók.

---

##  2.2 Webes Frontend (Web/)

* Belépés, regisztráció
* Főoldal, Játékkönyvtár, Áruház, Letöltések
* Beépített Chat modul
* Adományozási felület
* Admin felület:

  * Form alapú játékfeltöltés (név, leírás, fájl, ikon stb.)
* UI alapjai Figma design alapján készültek.

---

##  2.3 Backend + Adatbázis (WebDatabase/, Spring Boot)

* Java Spring Boot alkalmazás
* REST API végpontok
* Felhasználó kezelés (login, signup, szerepkörök)
* Játékadatok tárolása és kiszolgálása
* Admin funkciók (játékfeltöltés, módosítás)
* Chat kezelés + WebSocket kapcsolat
* Adomány tranzakciók
* Az alkalmazás fut:

  * **localhoston** (fejlesztés)
  * **AWS EC2** szerveren (production)

---

# 3. Telepítés és Futtatás

---

`Lásd: https://github.com/KonmaWasurenaide/SZFM_PROJEKT_2/blob/main/README.md`

##  3.1 Felhasználói oldal (kusp.games)

A platform publikus felhasználói telepítése nem szükséges.

1. Regisztráció → [https://kusp.games/login](https://kusp.games/login)
2. Bejelentkezés
3. Áruház → játékok könyvtárba helyezése
4. Játék:

   * **Böngészőben futtatható**
   * vagy **Windows exe letölthető**

---

##  3.2 Backend futtatása fejlesztőknek (localhost)

```bash
cd WebDatabase/
mvn spring-boot:run
```

Alap port: **8080**

Nginx AWS-en automatikusan redirecteli 80 → 8080.

---

##  3.3 AWS deploy (Production)

Ennek részleteit a projekt tartalmazza itt:

`/Markdowns/AWSdocs/awsdoc.md`

Tartalma:

* EC2 szerver felállítása
* Java és Spring telepítése
* app.jar deployolása
* Adatbázis indítása
* Nginx konfiguráció

  * 80 → 8080 forward
* Webapp élesítése

---

# 4. Sprint Dokumentáció

Az alábbiak a fejlesztési folyamat kronológiai összefoglalói.

---

## Sprint 1 – UI Tervezés

* Figma alapú UI prototípusok elkészítése

  * Regisztráció
  * Login
  * Főoldal
  * Játékoldal
* Képernyők dokumentálva screenshotokkal
* A cél a felület átlátható és esztétikus megtervezése volt.

---

## Sprint 2 – UI Implementálás + Adatbázis kapcsolat

* Figma UI implementálása a webes frontendbe
* Backend + SQL adatbázis összekötése
* Regisztráció működőképessé tétele
* Alap keretrendszer felépítése

---

## Sprint 3 – Fejlesztések befejezése

* Sprint 2-ben elkezdett funkciók véglegesítése
* Teljes frontend/backend integráció stabilizálása
* Teljes regisztrációs és login folyamat hibamentes működése

---

## Sprint 4 – Finomhangolás

* Jelszó elrejtése a UI-ban
* Adatbázis tartóssá tétele (no reset on restart)
* Design finomítás
* Stabilitási javítások

---

## Sprint 5 – AWS Struktúra

* AWS szerver helyreállítása
* Production környezet felépítése (EC2 + Nginx + Spring Boot)
* Dokumentáció elkészítése az AWS infrastruktúráról
* kusp.games éles futtatása

---

# 5. API Dokumentáció

(Kivonat a Javadoc + Markdown alapján)

### Főbb modulok:

* **UserController**

  * /signup
  * /login
  * /user/{id}

* **GameController**

  * /games (listázás)
  * /game/{id}
  * /game/upload (admin)

* **DownloadController**

  * /download/{gameId}

* **DonationController**

  * /donate

* **ChatController**

  * WebSocket endpoints

(A részletes kódszintű dokumentáció (**javadoc**) generálható a `WebDatabase` mappából.)

---

# 6. Felhasználói Útmutató

### 1. Regisztráció → belépés

### 2. Játék kiválasztása az áruházból

### 3. Könyvtárba helyezés

### 4. Játék indítása:

* **Weben**
* vagy **letöltve**

### 5. Chat

Bejelentkezett felhasználók kommunikálhatnak egymással.

### 6. Adomány

Lehetőség támogatni a fejlesztőket.

### 7. Admin funkciók

Admin bejelentkezés után elérhető:

* Új játék hozzáadása (név, leírás, fájl, ikon, stb.)

---

# 7. Csapat

### 🎮 GameDev Team

* **KonmaWasurenaide**
* **matyzol**

Feladatok:

* Unity játékfejlesztés
* AI, NavMesh, Physics
* WebGL és PC build készítés

#### Részletesebben lásd:
- https://github.com/KonmaWasurenaide/SZFM_PROJEKT_2/blob/main/Markdowns/UserStoryk/UserStory_KG.md
- https://github.com/KonmaWasurenaide/SZFM_PROJEKT_2/blob/main/Markdowns/UserStoryk/UserStory_MZ.md
- https://github.com/KonmaWasurenaide/SZFM_PROJEKT_2/blob/main/Markdowns/UserStoryk/UserStory_MZ%26KG.md

---

###  Web & DB & AWS Team

* **artiwastaken**
* **fazakasmatyi**

Feladatok:

* Web frontend + backend fejlesztés
* Adatbázis kezelés
* AWS deploy & szerverfelügyelet
* API integrációk

#### Részletesebben lásd: 
- https://github.com/KonmaWasurenaide/SZFM_PROJEKT_2/blob/main/Markdowns/UserStoryk/UserStory_BA.md
- https://github.com/KonmaWasurenaide/SZFM_PROJEKT_2/blob/main/Markdowns/UserStoryk/UserStory_FM.md

---

# 8. Licenc

A projekt **AGPL-3.0** licence alatt áll.
Ez biztosítja a szabad felhasználást, módosítást és terjesztést, megfelelő feltételek mellett.

---

# 9. Letöltések és Erőforrások

* Weboldal: [https://kusp.games/](https://kusp.games)
* GitHub repo: [https://github.com/KonmaWasurenaide/SZFM_PROJEKT_2](https://github.com/KonmaWasurenaide/SZFM_PROJEKT_2)
* AWS deploy dokumentáció: `Markdowns/AWSdocs/awsdoc.md`
* Projekt vezetése KanBan: Trello

---