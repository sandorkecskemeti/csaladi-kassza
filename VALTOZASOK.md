# Családi Kassza 5.3 – javítások

Minden alábbi pontot automatikus böngészős teszt ellenőriz: két készülék, szimulált Google Drive és Google-bejelentkezés, valamint szimulált Android-híd.

## Összeomlások, hibás működés
- **Fix tétel duplázódott:** újraindítás után ugyanarra a hónapra két példány keletkezett. Most minden havi példánynak rögzített azonosítója van, így két készülék sem hozhatja létre kétszer.
- **A törölt fix tétel visszajött**, és a havi ismétlést nem lehetett leállítani. Most törléskor választható: „csak ezt a hónapot” vagy „törlöm, és leállítom az ismétlést”. A Keretek fülön is leállítható.
- **A kimaradt hónapok nem pótlódtak**, ha az app nem volt megnyitva. Most a kimaradt hónapokat legfeljebb 12 hónapra visszamenőleg pótolja.
- **A „Létrehozás erre a hónapra” gomb összeomlott** (`importId is not defined`).
- **A kördiagram soraira kattintva hiba jött** (`gotoFiltered` nem létezett). A sorok most a kategóriára szűrt tétellistát nyitják meg, és a kategórianév nem tud kódot futtatni.
- **A bankimport visszavonása összeomlott** (`expanded.delete`), és a visszavonás gombja meg sem jelent, mert a tételek nem kapták meg az import azonosítóját.
- **A csatlakozó családtag nem kapta meg a családtagok listáját**, ha a családfő még nem módosított beállítást (hibás verzió-összehasonlítás). Emiatt a csatlakozás gyakorlatilag nem működött.

## Szinkron
- **Egyidejű mentés:** feltöltés előtt az app ellenőrzi, hogy más nem írt-e közben a fájlba (Drive: verziószám, WebDAV: ETag). Ha igen, újra egyesít, és nem ír felül.
- **A törölt tervezett tételek, megtakarítások és rögzített havi tételek nem jönnek vissza** (a törlésnek nyoma marad a fájlban). A módosításuk is átjut a többi készülékre (időbélyeget kapnak).
- **Az alap megtakarítások nem duplázódnak** a csatlakozáskor.
- **Szinkron közbeni mentés nem vész el** (a szinkron utána újra lefut).
- **Automatikus szinkron:** induláskor, előtérbe kerüléskor, a hálózat visszatérésekor és 5 percenként. A fejlécben látszik az állapot.
- **A meghívókód** csak akkor jelenik meg, ha már tartalmazza a családi fájl azonosítóját.
- **A Facebook- és Muse-adatok** nem kerülnek a közös családi fájlba.

## Jogosultság, adatvédelem
- **A csatlakozó tag nem lesz automatikusan családfő.** A „Ki vagy?” képernyő jelenik meg, és a választás a Google-fiókhoz kötődik.
- **Megszűnt a „teszteléshez váltható” személyváltó.** Helyette „Másik személy” (kilépés) gomb van.
- **Tételt csak a felírója vagy a családfő módosíthat, illetve törölhet.**
- **A Muse-import és a JSON-mentés betöltése csak családfőnek engedélyezett.** A Muse-import nem írhatja át a családtagokat és a szerepeket.
- **A Muse-export és a JSON-mentés** annak, aki „csak a sajátját látja”, csak a saját tételeit adja ki.
- **Android:** `allowBackup="false"`, így a Google-kulcs nem kerül a telefon felhőmentésébe.
- **Android:** a JavaScript-híd csak a Google bejelentkező oldalát nyithatja meg. A visszairányítást csak a saját Google-sémáról fogadja el. Külső linkek a böngészőben nyílnak meg, nem az app ablakában.
- A `tesseract.js` pontos verzióra rögzítve (5.1.1).

## Android
- **Szkenner:** Android 10-től a kamera közvetlenül indul (`capture`), képválasztásnál pedig felkínálja a kamerát is.
- **Mentés:** Android 8–9-en az üzenet a valódi mappát mutatja. Megszűnt a dupla, félrevezető „Letöltések” üzenet.
- **Verzió:** 5.3 (versionCode 44).

## Megjelenés
- **Alsó menü:** mind a 7 fül látszik kis kijelzőn is. Korábban a „Család” és a „Beállítás” kilógott.
- **Jelölőnégyzetek:** a felirataik minden témán olvashatók.

## Új: webes felület
- **Webes változat:** a `web/` mappa (PWA, offline is indul), Google Identity Services bejelentkezéssel. Lásd `WEB-TELEPITES.md`.

## Ismert korlátok
- **Rejtett tételek:** a „rejtett” és a „csak a sajátját látja” beállítás az appon belüli elrejtés. A közös Drive-fájlt bárki el tudja olvasni, akivel megosztották.
- **Családfők egyidejű módosítása:** ha két családfő egyszerre módosítja a család beállításait, az egyik módosítás elveszhet. Jóváhagyással ez ritka.
- **APK-aláírás:** az új APK v2-aláírással készült, új kulccsal (`android/alairo-kulcs/`). A régi appot ezért el kell távolítani (lásd az útmutató 6. pontját). **A kulcsot és a jelszót őrizd meg**, mert a későbbi frissítéseket ugyanezzel kell aláírni. Ha megvan az eredeti (UPLOAD) kulcs, a `dist/…-alairatlan.apk` azzal is aláírható; ekkor nem kell eltávolítani a régi appot.

## Építés
- **Web:** `./build-web.sh`
- **Android:** `./build-apk.sh` (JDK 17+, python3; az első futáskor letölti a `dx` és az `apksig` eszközt a Maven Centralról)
