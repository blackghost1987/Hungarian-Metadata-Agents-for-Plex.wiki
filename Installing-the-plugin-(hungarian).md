## Tesztelve a következő rendszereken/eszközökön
* Windows XP és Windows 7
* Max OSX 10.8.2
* ReadyNAS Duo v2
* Synology NAS
* CentOS

## Telepítés

**1. lépés:** Töltsd le a zip fájlt a githubról, az alábbi címről: https://github.com/blackghost1987/Port.hu-Metadata-Agent-for-Plex/archive/master.zip Tömörítsd ki valahova.

**1. lépés:** Keresd meg a Plex plugin könyvtárát. A plugin könyvtárat arról lehet felismerni hogy ilyen "valami.bundle" alakú könyvtárak vannak benne. A helye eléggé architektúra függő, a különböző esetek alább olvashatod:
  * Windows
     * A szerver óra melletti ikonján jobb gombbal kattintva "Open Plug-ins Folder" opciót kiválasztva megnyílik a plugins könyvtára a Sajátgépben
     * Egyébként az Application Data-ban kell keresni:
        * Windows XP: _C:\Documents and Settings\\***Your User Name***\Local Settings\Application Data\Plex Media Server\Plug-ins_
        * Windows Vista/7: _C:\Users\\***Your User Name***\AppData\Local\Plex Media Server\Plug-ins_
  * Mac
     * A plugin könyvtár helye: _~/Library/Application Support/Plex Media Server/Plug-ins_
  * Synology NAS
     * A plugin könyvtár helye: _/volume1/Plex/Library/Application Support/Plex Media Server/Plug-ins_
     * még várom a user visszajelzéseket hogy hogyan is lehet pontosan elérni
  * ReadyNAS
     * A plugin könyvtár helye: _/c/.plex/Library/Application Support/Plex Media Server/Plug-ins_
     * FTP-n kell belépni root-ként hogy el tudd érni

**3. lépés:** A kitömörített pluginból a Porthu.bundle könyvtárat másold át a Plex plugin könyvtárába. Ekkor elvileg a szerver automatikusan felismeri az új plugint és telepíti, de ha mégsem akkor lehet hogy újra kell indítani.

**4. lépés:** A Media Managerben az Agents menüpontban a FreeBase kategóriában meg kellett hogy jelenjen egy Porthu nevű plugin. Ezt pipáld be, majd húzd fel a kategórián belül a legtetejére, hogy prioritást kapjon az eredeti IMDB-s adatokhoz képest.

**5. lépés:** A meglévő Library Section-ök Metadata agent-jét állítsd a Freebase-re, ha eddig nem azon lett volna (Az Edit Section menüben az Advanced gombra kattintva nyílik le, a Primary Metadata Agent legyen a Freebase)

## Metaadatok frissítése
* Ha egy adott filmen a Refresh Metadata-ra kattintasz, akkor elvileg frissíti az adatokat. Ha nem akarja frissíteni az adatokat akkor valószínűleg rossz a beállításokban a prioritások sorrendje. Végső esetben nyomd meg az Unmatch majd a Match - Using FreeBase gombokat a film jobb gombos menüjében.
* Ha az összes filmen egyszerre akarod frissíteni az adatokat, akkor két megoldás van:
   * Töröld és add hozzá úrja az egész Library Sectiont. Persze ha a filmjeid kategorizálgatva vannak, meg egyéb adatok vannak hozzá, akkor így elveszik minden.
   * Használd a parancssori felületet, mert azzal egy egész section-re is el lehet indítani a Refresh Metadata parancsot
      * Ehhez először keressük meg a Plex könyvtárában a parancssorból futtatható programot
         * Windows esetén: A _"c:\Program Files\Plex\Plex Media Server\"_ könyvtárban a _"Plex Media Scanner.exe"_ fájl
         * Mac esetén: A _"/Applications/Plex Media Server.app/Contents/MacOS/"_ könyvtárban a _"Plex\ Media\ Scanner"_ fájl
      * Majd lépjünk be a könyvtárba, és írjuk be a program nevét és utána az alábbi kapcsolók valamelyikét:
         * _"--help"_ - a program súgója (pl.: _"Plex Media Scanner.exe" --help_)
         * _"--list"_ - a sectionök kilistázása, innen tudhatjuk meg a frissítendő section sorszámát
         * _"--refresh --deep --force --section X"_ - frissítési parancs, X helyére a section sorszáma kerül