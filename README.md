# Piroska Fogorvosi Magánrendelője – Online Időpontfoglaló Portál

Szoftverfejlesztő és -tesztelő vizsgaremek (2 fős projekt).

## Technológiák
- **Backend:** Node.js (v18+ / v22 LTS), Express 4, `express-session`
- **Adatbázis:** SQLite (Node.js beépített `node:sqlite` modul, C++ fordítás nélkül), MySQL referencia DDL (`adatbazis/schema_mysql.sql`)
- **Frontend:** Natív HTML5, CSS3 (reszponzív, mobilnézet hamburger-menüvel), JavaScript (`Fetch API`)
- **Tesztelés:** Node.js beépített `node:test` futtató (12 automatizált egységteszt)

## Mappaszerkezet
```
Piroska_Maganrendelo_Vizsgaremek/
├── adatbazis/
│   ├── schema.sql          # SQLite adatbázis-séma (DDL)
│   ├── schema_mysql.sql    # MySQL referencia-séma (DDL)
│   ├── seed.sql            # Referencia mintaadatok (SQL dump jellegű)
│   └── er_diagram.mmd      # Mermaid ER-diagram forrása
└── forraskod/
    ├── package.json
    ├── server/
    │   ├── server.js       # Express szerver belépési pont
    │   ├── db.js           # SQLite adatbázis-kapcsolat
    │   ├── seed.js         # Adatbázis inicializáló és mintaadat-feltöltő szkript
    │   ├── middleware/
    │   │   └── auth.js     # Session és szerepkör-ellenőrző middleware
    │   ├── utils/
    │   │   ├── password.js     # Biztonságos scrypt jelszó-hashelés
    │   │   └── bookingLogic.js # Önálló, tesztelhető idősáv- és ütközéslogika
    │   └── routes/
    │       ├── auth.js
    │       ├── treatments.js
    │       ├── dentists.js
    │       ├── appointments.js
    │       └── admin.js
    ├── tests/
    │   └── bookingLogic.test.js # 12 db node:test egységteszt
    └── public/
        ├── index.html      # Főoldal, árlista, orvosok, belépés/regisztráció modal
        ├── foglalas.html   # Páciens időpontfoglaló oldal
        ├── idopontjaim.html# Páciens profil és foglalások (24 órás lemondási szabállyal)
        ├── admin.html      # Asszisztensi / orvosi naptár, kezelés- és szabadságkezelő
        ├── css/style.css
        └── js/
            ├── auth.js
            ├── index.js
            ├── foglalas.js
            ├── idopontjaim.js
            └── admin.js
```

## Telepítés és indítás
Nincs szükség külön webszerver vagy adatbázis-szerver telepítésére, csak Node.js-re (v22.13+ LTS, v24 vagy v26).

### Hordozható (Portable) verzió – Node.js telepítése nélkül (pl. vizsgagépre)
1. Kattints duplán egyszer a gyökérmappában található **`build_portable.bat`** fájlra (internetkapcsolattal; Node.js nem szükséges hozzá). Ez automatikusan letölti a hivatalos hordozható Node.js v22 LTS futtatókörnyezetet, feltelepíti a csomagokat, felépíti az adatbázist, és lefuttatja a teszteket a `telepito_portable/` mappán belül.
2. Ezután a teljes `telepito_portable/` mappa átmásolható pendrive-ra vagy a vizsgagépre, ahol telepítés és internet nélkül a **`telepito_portable/inditas_portable.bat`** dupla kattintásával indítható (részletek: `telepito_portable/README.txt`).

### Gyors indítás Windows-on (dupla kattintás)
Kattints duplán a gyökérmappában található `inditas.bat` fájlra. Első indításkor automatikusan lefuttatja az `npm install` és az `npm run seed` parancsokat, elindítja a szervert, és megnyitja a `http://localhost:3000` oldalt a böngészőben.

### Kézi indítás terminálból

```bash
cd forraskod

# 1. Függőségek telepítése
npm install

# 2. Adatbázis létrehozása és feltöltése mintaadatokkal
npm run seed

# 3. Automata egységtesztek futtatása
npm test

# 4. Szerver indítása (http://localhost:3000)
npm start
```

> **Megjegyzés:** Az `npm run seed` futtatása előtt állítsd le a futó szervert (`Ctrl+C`), hogy a Windows ne zárolja az adatbázis-fájlt.

## Teszt felhasználói fiókok
| E-mail cím | Jelszó | Szerepkör | Név |
| :--- | :--- | :--- | :--- |
| `admin@piroskarendelo.hu` | `admin123` | `admin` | Nagy Ágnes (Recepció) |
| `piroska@piroskarendelo.hu` | `orvos123` | `dentist` | Dr. Kovács Piroska |
| `marton@piroskarendelo.hu` | `orvos123` | `dentist` | Dr. Szabó Márton |
| `anna@example.com` | `jelszo1` | `patient` | Kiss Anna |
| `bela@example.com` | `jelszo2` | `patient` | Tóth Béla |
