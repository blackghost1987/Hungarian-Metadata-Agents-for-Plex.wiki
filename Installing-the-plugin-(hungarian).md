## Tesztelve a következő rendszereken/eszközökön
* Windows XP és Windows 7
* Max OSX 10.8
* ReadyNAS Duo v2
* Synology NAS
* CentOS

## Telepítés

**1. lépés:** Töltsd le a zip fájlt a githubról, az alábbi címről: https://github.com/blackghost1987/Port.hu-Metadata-Agent-for-Plex/archive/master.zip Tömörítsd ki valahova.

**2. lépés:** Keresd meg a Plex plugin könyvtárát. A plugin könyvtárat arról lehet felismerni hogy ilyen "valami.bundle" alakú könyvtárak vannak benne. A helye eléggé architektúra függő, ezeket alább olvashatod:
  * Windows
     * A szerver óra melletti ikonján jobb gombbal kattintva "Open Plug-ins Folder" opciót kiválasztva megnyílik a plugins könyvtára a Sajátgépben
     * Egyébként az Application Data-ban kell keresni:
        * Windows XP: _C:\Documents and Settings\\***Felhasználónév***\Local Settings\Application Data\Plex Media Server\Plug-ins_
        * Windows Vista/7: _C:\Users\\***Felhasználónév***\AppData\Local\Plex Media Server\Plug-ins_
  * Mac
     * A plugin könyvtár helye: _~/Library/Application Support/Plex Media Server/Plug-ins_
  * Synology NAS
     * A plugin könyvtár helye: _/volume1/Plex/Library/Application Support/Plex Media Server/Plug-ins_
     * Elérése kicsit nehézkes, erről egy bővebb leírás itt: [Telepítés Synology NAS-ra](Installing-on-Synology-NAS)
  * ReadyNAS
     * A plugin könyvtár helye: _/c/.plex/Library/Application Support/Plex Media Server/Plug-ins_
     * FTP-n kell belépni root-ként hogy el tudd érni

**3. lépés:** A kitömörített pluginból a Porthu.bundle és/vagy a Filmkatalogus.bundle könyvtárat másold át a Plex plugin könyvtárába. Ekkor elvileg a szerver automatikusan felismeri az új plugint és telepíti, de ha mégsem akkor lehet hogy újra kell indítani.

**4. lépés:** Nyisd meg a Media Manager webes felületét, majd menj a Beállítások menüben az Agents (Ügynökök) fülre. Itt a Filmek / FreeBase kategóriában meg kellett hogy jelenjen egy Porthu és egy Filmkatalogus nevű plugin. Ezeket pipáld be, majd húzd fel őket a legtetejére, hogy prioritást kapjanak az eredeti IMDB-s adatokhoz képest (a jobb oldali négyzeteknél tudod megfogni a húzáshoz). A két plug-in kiválóan együttműködik, egyszerűen azt húzd feljebb, aminek az adatait fontosabbnak tartod, a második helyen lévő csak akkor fog adatokat szolgáltatni ha az elsőnek nem sikerült.

**5. lépés:** A meglévő film section-jaid (könyvtáraid) beállításaiban (Szerkesztés gomb) kattints a Speciális beállítások megjelneítésére, majd agent-nek (ügynöknek) válaszd a Freebase-t, ha eddig nem azon lett volna.

**6. lépés:** KÉSZ :) Az újonnan hozzáadott filmek már magyar címmel és tartalommal kell hogy megjelenjenek. Ha nem szeretnéd a média könyvtáradat törölni és újra létrehozni, akkor az alábbi módszerek valamelyikével frissítheted a korábban letöltött metaadatokat.

## Metaadatok frissítése
* Ha egy adott filmen a Refresh (Frissítés) gombra kattintasz, akkor elvileg frissíti az adatokat. Ha nem akarja frissíteni az adatokat akkor valószínűleg rossz a beállításokban a prioritások sorrendje. Végső esetben nyomd meg az Unmatch (Különböző), majd a Fix Incorrect Match (Hibás találatok javítása) menüben újra keresd meg és válaszd ki a megfelelő filmet.
* Ha az összes filmen egyszerre akarod frissíteni az adatokat, akkor két megoldás van:
   * Menj a film section (könyvtár) adatlapjára a Manage (Kezelés) gombbal, és válaszd a Force Refresh (Kényszerített frissítés) gombot
   * Ha az előző nem segít, akkor használd a parancssori felületet:
      * Ehhez először keressük meg a Plex könyvtárában a parancssorból futtatható programot
         * Windows esetén: A _"c:\Program Files\Plex\Plex Media Server\"_ könyvtárban a _"Plex Media Scanner.exe"_ fájl
         * Mac esetén: A _"/Applications/Plex Media Server.app/Contents/MacOS/"_ könyvtárban a _"Plex\ Media\ Scanner"_ fájl
      * Majd lépjünk be a könyvtárba, és írjuk be a program nevét és utána az alábbi kapcsolók valamelyikét:
         * _"--help"_ - a program súgója (pl.: _"Plex Media Scanner.exe" --help_)
         * _"--list"_ - a sectionök kilistázása, innen tudhatjuk meg a frissítendő section sorszámát
         * _"--refresh --deep --force --section X"_ - frissítési parancs, X helyére a section sorszáma kerül