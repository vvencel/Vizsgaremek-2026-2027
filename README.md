# Vizsgaremek-2026-2027

# Városi Hibabejelentő Rendszer

**Résztvevők:** Vizer Vencel, Stiener Máté Bendegúz

## Tartalomjegyzék

1. [A projekt célja](#a-projekt-célja)
2. [Funkcionális követelmények](#funkcionális-követelmények)
3. [Rendszerarchitektúra](#rendszerarchitektúra)
4. [Adatmodell](#adatmodell)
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


## A rendszer adatmodelljének felépítése:<ins>

Az alkalmazás adatbázisának központi magja a **"bejelentések"** tábla. Ebben tárolódik a bejelentést író **felhasználó azonosítója**, a bejelentett **eset kategóriája**, a kategória alapú **prioritásának azonosítója**, a **bejelentés státusza**, a **városrész/kerület azonosítója**, amelyből a bejelentés érkezett, a **bejelentés közigazgatási címe** (közterület neve és épületszám), egy **rövid leírás** a bejelentésről, és a **bejelentés létrehozásának időpontja**.

A **"felhasználók"** reláció tárolja a regisztrált lakosok és a belső dolgozók adatait egyaránt. Minden felhasználóról tárol egy **nevet**, egy **kapcsolattartó e-mail címet**, egy **belépési jelszót**, és egy **szerep azonosítót**. A szerepek megnevezései a **"szerepek"** táblában jelennek meg.

A **"szervezetek"** tábla tárolja a javításokat végző **szervek neveit**, egy **kapcsolattartó e-mail** címet és egy **kapcsolattartó telefonszámot**.

A **"kategóriák"** nevű relációban tároljuk a **hiba típusok neveit**, az elhárításukért **felelős szervezetek azonosítóját**, és a **hibatípus prioritását**.

A **"körzetek"** tábla a település **körzeteinek/városrészeinek nevét** és **irányítószámát** tárolja.

A **"státuszok"** relációban a bejelentések lehetséges **állapotainak nevei** tárolódnak.

A **"feladatok"** táblában tárolódnak a szervezetek és ügyintézők számára létrehozott munkalapok. Ezekben szerepel a **bejelentés azonosítója**, a javítást végző **szervezet azonosítója**, a munkálatok tervezett **határideje**, és a javítások becsült vagy valós **költsége**.

A belső kommunikációt szolgálja a **"megjegyzések"** tábla, amelyben tárolódik a **bejelentés azonosítója**, amelyhez a megjegyzést a felhasználó fűzi, a megjegyzést író **felhasználó azonosítója**, a megjegyzés **szövege**, **típusának azonosítója** (a típusnevek a **"megjegyzés-típusok"** táblában tárolódnak), és a megjegyzés **létrehozásának dátuma**.

A **"szavazatok"** tábla egy közösségi funkciót lát el, amelyben a lakosok jelezhetik, ha egy adott hiba őket is érinti, ezzel segítve az önkormányzat munkáját a hiba skálájának felmérésében. Ez a reláció tárolja a **bejelentés azonosítóját**, amelyre a szavazatok érkeznek, a **felhasználók azonosítóját**, akik szavaztak a bejelentésre (egy esetre egy felhasználó csak egyszer szavazhat), és a szavazás **létrehozásának dátumát**.
