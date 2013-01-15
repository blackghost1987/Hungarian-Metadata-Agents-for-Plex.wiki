## Tesztelve a következő rendszereken/eszközökön
* Windows XP és Windows 7
* Max OSX 10.8.2
* ReadyNAS Duo v2
* Synology NAS
* CentOS

## Telepítés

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

**2. lépés:** Töltsd le a zip fájlt a githubról, az alábbi címről: https://github.com/blackghost1987/Port.hu-Metadata-Agent-for-Plex/archive/master.zip Tömörítsd ki valahova, és a Porthu.bundle könyvtárat másold át belőle a Plex plugin könyvtárába. Ekkor elvileg a szerver automatikusan felismeri az új plugint és telepíti, de ha mégsem akkor lehet hogy újra kell indítani.

**3. lépés:** A Media Managerben az Agents menüpontban a FreeBase kategóriában meg kellett hogy jelenjen egy Porthu nevű plugin. Ezt pipáld be, majd húzd fel a kategórián belül a legtetejére, hogy prioritást kapjon az eredeti IMDB-s adatokhoz képest.

**4. lépés:** A meglévő Library Section-ök Metadata agent-jét állítsd a Freebase-re, ha eddig nem azon lett volna (Az Edit Section menüben az Advanced gombra kattintva nyílik le, a Primary Metadata Agent legyen a Freebase)

## Metaadatok frissítése
* Ha egy adott filmen a Refresh Metadata-ra kattintasz, akkor elvileg frissíti az adatokat. Ha nem akarja frissíteni az adatokat akkor valószínűleg rossz a beállításokban a prioritások sorrendje. Végső esetben nyomd meg az Unmatch majd a Match - Using FreeBase gombokat a film jobb gombos menüjében.
* Ha az összes filmen egyszerre akarod frissíteni az adatokat, akkor két megoldás van:
   * Töröld és add hozzá úrja az egész Library Sectiont. Persze ha a filmjeid kategorizálgatva vannak, meg egyéb adatok vannak hozzá, akkor így elveszik minden.
   * Használd a parancssori felületet, mert azzal egy egész section-re is el lehet indítani a Refresh Metadata parancsot. Az alábbi leírás a Windows-os verzió alapján készült, de gyanítom a Linuxos/Mac-es verziós is hasonló.
      * A program könyvtárában van egy exe, Plex Media Scanner névre hallgat. Ha a parancssorban elnavigálsz a program könyvtárába, és beírod hogy _"Plex Media Scanner.exe" --help_ akkor kiírja a működését.
      * A --list kapcsolóval kilistázza a sectionöket, valahogy így: _"Plex Media Scanner.exe" --list_ A frissítendő section számát kell megjegyezni, mert majd ezzel lehet rá hivatkozni.
      * A --refresh kapcsolóval lehet az egész sectiont frissíteni, valahogy így: _"Plex Media Scanner.exe" --refresh --deep --force --section 4_ A 4-es helyett a section száma jön nyilván.