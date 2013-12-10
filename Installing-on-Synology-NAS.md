# Képes útmutató
Az alábbi oldalon található egy részletes, képekkel illusztrált leírás, köszönet érte MaXX-nak és CMG-nek:

http://ds412plus.wordpress.com/2013/03/19/plex-filmadatok-magyarul/

A biztonság kedvéért itt egy szöveges leírás is:

# SSH engedélyezése
Első lépés hogy engedélyezzük az SSH szolgáltatást a DSM->Vezérlőpult->Terminál oldalon. Vigyázat, ezzel hozzáférést biztosítunk a NAS parancssori felületéhez, így feltétlenül állítsunk be erős jelszót és/vagy helyezzük el a NAS-t tűzfal/router mögött!

# Fájlrendszer elérése
Ha működik az SSH akkor két lehetőségünk van:

## Midnight Commander
1. Telepítsük a NAS-ra Midnight Commandert programot a SynoCommunity oldalról.
2. Telepítsük a PuTTY programot számítógépünkre
3. A PuTTY segítségével csatlakozzunk SSH-val a NAS címére (22-es port, felhasználónév: _root_, jelszó: az admin felhasználó jelszava)
4. Ha sikerül a bejelentkezés, akkor a NAS parancssori felülete fogad minket
5. Az mc parancssal indítsuk el a Midnight Commandert, amely egy kétpaneles fájlkezelő, segítségével megkereshetjük a Plugin könyvtárat.

## Belépés SFTP-vel
1. Telepítsük a WinSCP-t (vagy más SFTP klienst) számítógépünkre
2. Csatlakozzunk SFTP prtokollal a NAS címére (22-es port, felhasználónév: _root_, jelszó: az admin felhasználó jelszava)
3. Sikeres bejelentkezés esetén egy kétpaneles fájlkezelő fogad minket, melynek segítségével elérhetjük a NAS fájlrendszerét, és oda fájlokat másolhatunk a számítógépünkről

# A Plug-in könyvtár megkeresése
Keressük meg a Plex telepítési helyét, valami hasonló útvonalon:
_/volume1/Plex/Library/Application Support/Plex Media Server/Plug-ins_
A plugin könyvtárat arról lehet felismerni hogy ilyen "valami.bundle" alakú könyvtárak vannak benne.

# A Plug-in telepítése
Másoljuk ide a Porthu.bundle és Filmkatalogus.bundle könyvtárakat, és folytassuk a telepítést az útmutató következő lépésével.