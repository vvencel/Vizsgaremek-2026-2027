# Vizsgaremek-2026-2027

# Városi Hibabejelentő Rendszer

**Résztvevők:** Vizer Vencel, Stiener Máté Bendegúz

## Tartalomjegyzék

1. [A projekt célja](#a-projekt-célja)
2. [Funkcionális leírások](#funkcionális-leírások)
3. [Rendszerarchitektúra](#rendszerarchitektúra)
4. [Adatmodell](#a-rendszer-adatmodelljének-felépítése)
5. [Egyed–kapcsolat diagram](#egyedkapcsolat-diagram)
6. [Adatbázistáblák](#adatbázistáblák)
7. [REST API terv](#rest-api-terv)
8. [React felület](#react-felület)
9. [Projektstruktúra](#projektstruktúra)
10. [Dokumentáció és források](#dokumentáció-és-források)
11. [Projektcsapat és feladatmegosztás](#projektcsapat-és-feladatmegosztás)
12. [Telepítés és futtatás](#telepítés-és-futtatás)

---

## A projekt célja

Egy első sorban kisebb városok számára létrehozott alkalmazás, amely lehetőséget nyújt a település lakói számára, hogy különféle közmű-szolgáltatásokkal kapcsolatos, közvetlen életveszélyt nem jelentő problémákat jelentsenek be a városi önkormányzat számára. Az önkormányzat munkatársai az alkalmazáson keresztül nyomon követhetik a városban kialakuló szolgáltatásokkal kapcsolatos rendellenességeket, a bejelentések státuszát, és priorizálhatják az egyes eseteket.

**Tervezett végeredmény:** A felhasználó bejelentést tehet egy közszolgáltatással kapcsolatos hibát, megtekintheti a településen bejelentett üzemzavarokat, és szavazhat, hogy érinti-e a probléma. Az adminisztrátor megtekintheti az eseteket és a rájuk érkezett szavazatokat, megváltoztathatja a bejelentések állapotát, és létrehozhat megjegyzéseket belsős kollégák számára.


## Funkcionális leírások

| Modul | Funkció |
|---|---|
| Felhasználók | Adminisztrátor és lakos szerepkör |
| ... | ... |


## Rendszerarchitektúra
```mermaid
flowchart TD
    R["React frontend"] -->|"HTTP / JSON"| N["Node.js + Express REST API"]
    N -->|"SQL"| M[("MySQL")]
    P["phpMyAdmin"] --> M
```

## A rendszer adatmodelljének felépítése<ins>

Az alkalmazás adatbázisának központi magja a **"bejelentések"** tábla. Ebben tárolódik a bejelentést író **felhasználó azonosítója**, a bejelentett **eset kategóriája**, a kategória alapú **prioritásának azonosítója**, a **bejelentés státusza**, a **városrész/kerület azonosítója**, amelyből a bejelentés érkezett, a **bejelentés közigazgatási címe** (közterület neve és épületszám), egy **rövid leírás** a bejelentésről, és a **bejelentés létrehozásának időpontja**.

A **"felhasználók"** reláció tárolja a regisztrált lakosok és a belső dolgozók adatait egyaránt. Minden felhasználóról tárol egy **nevet**, egy **kapcsolattartó e-mail címet**, egy **belépési jelszót**, és egy **szerep azonosítót**. A szerepek megnevezései a **"szerepek"** táblában jelennek meg.

A **"szervezetek"** tábla tárolja a javításokat végző **szervek neveit**, egy **kapcsolattartó e-mail** címet és egy **kapcsolattartó telefonszámot**.

A **"kategóriák"** nevű relációban tároljuk a **hiba típusok neveit**, az elhárításukért **felelős szervezetek azonosítóját**, és a **hibatípus prioritását**.

A **"körzetek"** tábla a település **körzeteinek/városrészeinek nevét** és **irányítószámát** tárolja.

A **"státuszok"** relációban a bejelentések lehetséges **állapotainak nevei** tárolódnak.

A **"feladatok"** táblában tárolódnak a szervezetek és ügyintézők számára létrehozott munkalapok. Ezekben szerepel a **bejelentés azonosítója**, a javítást végző **szervezet azonosítója**, a munkálatok tervezett **határideje**, és a javítások becsült vagy valós **költsége**.

A belső kommunikációt szolgálja a **"megjegyzések"** tábla, amelyben tárolódik a **bejelentés azonosítója**, amelyhez a megjegyzést a felhasználó fűzi, a megjegyzést író **felhasználó azonosítója**, a megjegyzés **szövege**, **típusának azonosítója** (a típusnevek a **"megjegyzés-típusok"** táblában tárolódnak), és a megjegyzés **létrehozásának dátuma**.

A **"szavazatok"** tábla egy közösségi funkciót lát el, amelyben a lakosok jelezhetik, ha egy adott hiba őket is érinti, ezzel segítve az önkormányzat munkáját a hiba skálájának felmérésében. Ez a reláció tárolja a **bejelentés azonosítóját**, amelyre a szavazatok érkeznek, a **felhasználók azonosítóját**, akik szavaztak a bejelentésre (egy esetre egy felhasználó csak egyszer szavazhat), a szavazás **létrehozásának dátumát**, illetve az esetre beérkezett szavaztok számát.

<img width="1619" height="905" alt="adatmodell" src="https://github.com/user-attachments/assets/8a059676-a519-446e-826d-394d5dc94603" />


## Egyed-kapcsolat - diagram


## Adatbázistáblák
<details>
<summary><strong>felhasznalok</strong> – felhasználók neve és kontaktja</summary>

`id` (PK), `nev`, `email`, `jelszo-hash`,`szerep-id`,.

</details>

<details>
<summary><strong>szerepek</strong> – felhasználói szerepek nevei</summary>

`id` (PK), `nev`.

</details>

<details>
<summary><strong>szervezetek</strong> – javításokért felelős szervezetek elérhetőségei</summary>

`id` (PK), `nev`, `kapcsolattarto_email`

</details>

<details>
<summary><strong>kategoriak</strong> – a hibák típusai</summary>

`id` (PK), `nev`, `felelos_szervezet_id`.

</details>

<details>
<summary><strong>korzetek</strong> – városrészek hatékonyabb szűréshez és felelősök rendeléséhez</summary>

`id` (PK), `nev`, `iranyitoszam`.

</details>

<details>
<summary><strong>statuszok</strong> – az ügyek életciklusa</summary>

`id` (PK), `nev`.

</details>

<details>
<summary><strong>bejelentesek</strong> – a központi mag</summary>

`id` (PK), `felhasznalo_id`, `kategoria_id`, `kategoria_id`, `statusz_id`, `kerulet_id`, `cim`, `szel/hossz`, `leiras`, `letrehozva/frissitve`.

</details>

<details>
<summary><strong>feladatok</strong> – munkalapok ügyintézőknek/szervezeteknek</summary>

`id` (PK), `bejelentes_id`, `szervezet_id`, `hatarido`, `koltseg`.

</details>

<details>
<summary><strong>megjegyzesek</strong> – belső kommunikációhoz</summary>

`id` (PK), `bejelentes_id`, `felhasznalo_id`, `szoveg`, `tipus_id`, `letrehozva`.

</details>

<details>
<summary><strong>megjegyzes-tipusok</strong> – megjegyzések típusai</summary>

`lakossagi` (PK), `belso_ugyintezoi`, `statusz_valtozas_naplo`.

</details>

<details>
<summary><strong>szavazatok</strong> – közösségi funkció: a lakosok jelezhetik, ha őket is érinti a hiba</summary>

`id` (PK), `bejelentes_id`, `felhasznalo_id`, `szavazat_szam`, `letrehozva_ekkor`

Egy felhasználó csak egyszer szavazhat egy ügyre.
</details>

## REST API-terv


## React-felület
A tervezett oldalak: vezérlőpult, bejelentések, új rendszerhiba jelentése, illetékes szervezetek, szavazatok, statisztikák és bejelentkezés. A felületek külön jelezzék a betöltés, mentés, sikertelen kérés és üres találat állapotát.

## Projektstruktúra
```text
AutoProject/
├── Backend/
│   └── src/
│       ├── config/
│       ├── routes/
│       ├── controllers/
│       ├── services/
│       ├── models/
│       ├── middleware/
│       └── app.js
├── Frontend/
│   └── src/
├── database/
│   ├── schema.sql
│   └── seed.sql
├── docs/
│   └── images/ (hamarosan)
│       ├── adatmodell.png
│       └── egyed_kapcsolat.png
├── compose.yaml
└── README.md
```

## Dokumentáció és források

- [Express útvonalkezelés](https://expressjs.com/en/guide/routing/)
- [React hivatalos oktatóanyag](https://react.dev/learn)
- [MySQL tranzakciók](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-model.html)
- [Docker Compose](https://docs.docker.com/compose/gettingstarted/)

## Projektcsapat és feladatmegosztás
| Szerepkör | Elsődleges feladat |
|---|---|
| Adatbázis-fejlesztő | ER-modell, SQL-scriptek, kulcsok, tesztadatok |
| Backend-fejlesztő | Express API, üzleti logika, hitelesítés, API-tesztek |
| Frontend-fejlesztő | React felület, űrlapok, API-integráció, felhasználói tesztek |

### Verziókezelési munkamenet

1. Egy feladathoz külön fejlesztői ág (`feature/...`) készül.
2. A módosítást a fejlesztő teszteli és dokumentálja.
3. Pull requestben történik a kódellenőrzés.
4. A jóváhagyott változtatás a `main` ágba kerül.
5. A projekt állapota a README tesztelési ellenőrzőlistájában követhető.

## Telepítés és futtatás

**Ez a fejezet előkészítés.** A jelenlegi dokumentációs csomag még nem tartalmazza a futtatáshoz szükséges backend- és frontend-projektet, illetve a `compose.yaml` fájlt. Az alábbi eljárás csak a megvalósítás után lesz használható.

### Tervezett fejlesztői környezet

- Node.js és npm
- MySQL adatbázis
- Visual Studio Code
- Postman (API-teszteléshez)
- Docker Desktop és Docker Compose (konténeres futtatáshoz)

### Tervezett indítási folyamat

1. A GitHub-repozitórium klónozása.
2. Környezeti változók beállítása `.env.example` alapján.
3. A MySQL-adatbázis inicializálása a `database/schema.sql` és `database/seed.sql` fájlokkal.
4. A Node.js backend függőségeinek telepítése és szerver indítása.
5. A React frontend függőségeinek telepítése és fejlesztői szerver indítása.
6. A REST API és a böngészős felület ellenőrzése.

A pontos parancsokat a tényleges projektfájlok elkészítése után dokumentáljuk, hogy a README ne tartalmazzon nem működő utasításokat.

[⬆ Vissza a tartalomjegyzékhez](#tartalomjegyzék)
