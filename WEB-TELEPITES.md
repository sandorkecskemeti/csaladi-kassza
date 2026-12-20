# Családi Kassza – webes felület üzembe helyezése

A `web/` mappa egy teljes, önálló webes változat. Ugyanaz az app, mint az APK-ban, és ugyanazt a családi Drive-fájlt használja. Telefonon „Hozzáadás a kezdőképernyőhöz” paranccsal appként is menthető, és internet nélkül is megnyílik.

Fájlok: `index.html`, `manifest.webmanifest`, `sw.js` (offline gyorsítótár), `icon.svg`.

## 1. Feltöltés egy https címre

A Google-bejelentkezés csak **https** címen működik. Bármelyik ingyenes statikus tárhely jó, például:

- **GitHub Pages:** hozz létre egy repót, töltsd fel a `web/` mappa tartalmát, majd Settings → Pages → „Deploy from branch”. A cím ilyen lesz: `https://<felhasználó>.github.io/<repo>/`.
- **Netlify Drop:** a `web` mappát húzd rá a https://app.netlify.com/drop oldalra.

Az adatok nem a tárhelyen vannak, hanem a böngészőben és a családi Drive-fájlban. A tárhely csak az app fájljait szolgálja ki.

## 2. Webes Google-kliens létrehozása (egyszer)

Ugyanabban a Google Cloud projektben, ahol az Android-kliens is van (`1023420727368-…`):

1. **APIs & Services → Credentials → Create credentials → OAuth client ID**
2. Application type: **Web application**
3. **Authorized JavaScript origins:** a tárhely címe, útvonal nélkül, például `https://felhasznalo.github.io`
4. Mentés után másold ki a **Client ID**-t (`….apps.googleusercontent.com`).

Itt nem kell átirányítási URI. A webes változat a Google felugró bejelentkező ablakát használja.

A **Test users** listában (OAuth consent screen) legyen benne minden családtag Gmail-címe, ugyanúgy, mint az Androidnál.

## 3. A Client ID megadása az appban

Kétféleképpen adhatod meg:

- **Egyszerűbb:** nyisd meg a webcímet → Beállítás fül → „Webes Google-kliens azonosító” → Mentés. A családfő meghívókódja ezután tartalmazza, így a családtagoknak nem kell beírniuk.
- **Beépítve:** az `app/index.html`-ben a `const GWEB_CLIENT_ID="";` sorba írd be, majd futtasd a `./build-web.sh` parancsot, és töltsd fel újra a `web/` mappát.

## Eltérések a webes és az Android-változat között

| | Android-app | Web |
|---|---|---|
| Google-bejelentkezés | tartós (kb. 7 naponta kell újra, amíg tesztüzemben van) | óránként lejáró token; ha lejárt, a „Drive szinkron most” gomb egy kattintással megújítja |
| Kamera a szkennerhez | Android 10-től közvetlenül | a böngésző kamerája / fájlválasztója |
| Fájlmentés | Letöltések mappa | a böngésző letöltése |

## Frissítés

Az `app/index.html` a közös forrás. Módosítás után:

- web: `./build-web.sh`, majd töltsd fel újra a `web/` mappát. Az `sw.js` hálózat-először működik, így a felhasználók a következő megnyitáskor már az új változatot kapják.
- Android: `./build-apk.sh` (lásd `VALTOZASOK.md`). Az `android/eszkozok/patchmanifest.py`-ban emeld a verziószámot.
