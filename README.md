Dokumentáció


Digitális technika II. projekt

Autós és gyalogos közlekedési lámpa Arduino UNO segítségével


Elérhető: 
<img width="1280" height="800" alt="Screenshot 2026-05-23 at 22 31 50" src="https://github.com/user-attachments/assets/7fe86989-5afc-4047-908d-0ed3ebb9780b" />
[https://www.tinkercad.com/things/9xqhhD0kbhv-autos-lampa-es-gyalogos-lampa-nyomogombbal-kerheto-atkeles/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard%2Fdesigns%2Fall](https://www.tinkercad.com/things/84nhM9VqkkA-cool-tumelo?sharecode=j6-aEWw4V84dUJLL4Ab2vgy0LZFowL6fONo67HN1bx4)

1. Bevezetés
A Digitális technika II. tantárgy projektfeladatának célja egy egyszerű közlekedési lámpa rendszer elkészítése volt Arduino UNO mikrovezérlő segítségével. A projektet a TinkerCAD online szimulációs környezetben készítettem el, amely lehetőséget biztosít elektronikai áramkörök tervezésére, szimulálására és Arduino programok futtatására.
A feladat egy olyan rendszer létrehozása volt, amely egy autós közlekedési lámpát és egy gyalogos átkelőhelyet vezérel. A gyalogos egy nyomógomb segítségével kérhet átkelést, amelyre a rendszer automatikusan reagál. A működés hasonló a valós közlekedési lámpák működéséhez.
A projekt során megismerkedtem az Arduino alapvető működésével, a digitális bemenetek és kimenetek kezelésével, valamint az elektronikai áramkörök felépítésével. A feladat lehetőséget adott arra is, hogy gyakorlatban alkalmazzam a programozási logikát és az időzítések használatát.
A projekt teljes forráskódja megtalálható a zebra.cpp fájlban, illetve a TinkerCAD projekt kód részében is elérhető.

2. A projekt célja
A projekt elsődleges célja egy egyszerű intelligens közlekedési rendszer szimulálása volt. A rendszernek biztosítania kellett, hogy az autós és a gyalogos forgalom szabályozott módon működjön.
Normál esetben az autós forgalom elsőbbséget élvez, ezért alaphelyzetben az autós zöld lámpa világít. A gyalogos lámpa ilyenkor pirosan világít, ami azt jelzi, hogy az átkelés nem engedélyezett.
A gyalogos a nyomógomb segítségével jelezheti átkelési szándékát. A gomb megnyomása után a rendszer automatikusan végrehajtja a lámpák váltását. Ez a működés valós közlekedési helyzetet modellez.
A projekt célja az is volt, hogy megértsem az Arduino vezérlés logikáját, valamint azt, hogyan lehet különböző elektronikai elemeket együtt működtetni.

3. Felhasznált eszközök és alkatrészek
A projekt elkészítéséhez több különböző elektronikai alkatrészt használtam fel. A rendszer központi eleme az Arduino UNO mikrovezérlő volt, amely a teljes működést vezérelte.
A következő alkatrészeket használtam:
Arduino UNO
Breadboard
5 darab LED
220 ohmos ellenállások
Nyomógomb
Összekötő vezetékek
Az öt LED közül három az autós lámpát szimulálta:
piros
sárga
zöld
A másik két LED a gyalogos lámpát jelenítette meg:
piros
zöld
A LED-ek mellé 220 Ω-os ellenállások kerültek. Ezek feladata az volt, hogy korlátozzák az áramerősséget és megvédjék a LED-eket a károsodástól.
A nyomógomb segítségével a gyalogos kérhette az átkelést. A gomb jelet küldött az Arduino számára, amely ezután végrehajtotta a lámpák váltását.

4. A TinkerCAD környezet bemutatása
A projektet a TinkerCAD online szimulációs rendszerben készítettem el. A TinkerCAD egy böngészőből használható alkalmazás, amely lehetővé teszi elektronikai áramkörök építését és Arduino programok futtatását.
A program előnye, hogy valódi alkatrészek nélkül is kipróbálhatók az áramkörök. Ez különösen hasznos tanulási célokra, mert a hibák könnyen javíthatók, és nincs szükség fizikai hardverre.
A TinkerCAD-ben először létre kellett hozni egy új áramkört, majd elhelyezni az Arduino UNO-t és a breadboardot. Ezután hozzáadtam a LED-eket, ellenállásokat és a nyomógombot.
A rendszer vezetékezése után a TinkerCAD lehetőséget biztosított a programkód megírására és a szimuláció elindítására. A „Start Simulation” gomb segítségével ellenőrizni lehetett az áramkör helyes működését.

5. Az áramkör felépítése
Az áramkör megépítése során minden LED külön digitális kimenetre csatlakozott. Az Arduino digitális pinjei vezérelték a LED-ek működését.
Az alábbi bekötést alkalmaztam:
Arduino pin	Funkció
D2	Autós piros LED
D3	Autós sárga LED
D4	Autós zöld LED
D5	Gyalogos piros LED
D6	Gyalogos zöld LED
D7	Nyomógomb
A LED-ek egyik lába az Arduino megfelelő digitális pinjére csatlakozott, míg a másik láb ellenálláson keresztül a GND-re került.
A nyomógomb az Arduino egyik bemenetére lett kötve. A gomb megnyomásakor az Arduino HIGH jelet érzékelt.
Az áramkör építése során külön figyelmet kellett fordítani a helyes polaritásra és a megfelelő bekötésekre. Többször ellenőriztem a vezetékeket, mert már egyetlen hibás kapcsolat is a teljes rendszer hibás működését okozhatta.

6. A program működésének ismertetése
A projekt programozása Arduino nyelven történt, amely a C++ programozási nyelvre épül. A program célja az volt, hogy automatikusan vezérelje a lámpákat és kezelje a nyomógomb működését.
A program két fő részből áll:
setup()
loop()
A setup() függvény csak egyszer fut le a program indulásakor. Ebben történik a pinek beállítása bemenetként vagy kimenetként.
A loop() függvény folyamatosan ismétlődik. Ebben figyeli a rendszer a nyomógomb állapotát és vezérli a lámpákat.
A program egyik fontos része a gomb állapotának ellenőrzése. Ha a gombot megnyomják, a rendszer elindítja a lámpák váltását.
A működés során először az autós zöld lámpa kapcsol ki, majd a sárga lámpa villogni kezd. Ez figyelmezteti az autósokat arra, hogy hamarosan meg kell állniuk.
Ezután az autós piros lámpa világítani kezd, miközben a gyalogos zöld lámpa bekapcsol. A gyalogosok ekkor biztonságosan átkelhetnek az úttesten.
Néhány másodperc elteltével a rendszer visszaáll alaphelyzetbe, és ismét az autós zöld lámpa világít.
A program teljes forráskódja a zebra.cpp fájlban található, illetve a TinkerCAD projekt kód részében is megtekinthető.

7. A projekt működési folyamata
A rendszer működése több lépésből áll.

7.1 Alaphelyzet
Alaphelyzetben:
az autós zöld lámpa világít,
a gyalogos piros lámpa világít.
Ebben az állapotban az autók haladhatnak, a gyalogosok pedig várakoznak.

7.2 Gomb megnyomása
Amikor a gyalogos megnyomja a nyomógombot, az Arduino érzékeli a jelet és elindítja a lámpaváltási folyamatot.
Először az autós zöld lámpa kikapcsol, majd a sárga lámpa többször villog. Ez figyelmezteti az autósokat a közelgő megállásra.

7.3 Átkelési szakasz
A sárga villogás után az autós piros lámpa bekapcsol, a gyalogos zöld lámpa pedig világítani kezd.
Ebben az időszakban a gyalogosok biztonságosan átkelhetnek az úton.
A rendszer körülbelül 5 másodpercig engedélyezi az átkelést.

7.4 Visszaállás
Az idő letelte után a gyalogos zöld lámpa kikapcsol, a gyalogos piros lámpa pedig ismét világítani kezd.
Ezután az autós piros lámpa kikapcsol, és az autós zöld lámpa újra bekapcsol.
A rendszer visszatér alapállapotba, majd várja a következő gombnyomást.

8. A projekt során szerzett tapasztalatok
A projekt elkészítése során sok új ismeretet szereztem az Arduino és az elektronikai áramkörök működéséről.
Kezdetben nehézséget okozott a breadboard használata és az alkatrészek helyes bekötése. Többször előfordult, hogy egy LED nem világított vagy a gomb nem működött megfelelően. Ezeket a hibákat a kapcsolások ellenőrzésével sikerült kijavítani.
A TinkerCAD szimulációs rendszer nagy segítséget jelentett, mert lehetőség volt az áramkör tesztelésére valódi alkatrészek használata nélkül.
A projekt során fejlődött a problémamegoldó képességem és jobban megértettem a programozási logikát is.

9. Továbbfejlesztési lehetőségek
A projekt több módon továbbfejleszthető lenne.
Lehetséges fejlesztések:
hangjelzés hozzáadása,
visszaszámláló kijelző használata,
automatikus időzített lámpaváltás,
villogó gyalogos zöld jelzés,
több kereszteződés kezelése.
Ezekkel a fejlesztésekkel a rendszer még jobban hasonlíthatna egy valódi közlekedési lámpára.

10. Összegzés
Összességében a projekt sikeresen megvalósította egy egyszerű közlekedési lámpa működését Arduino UNO segítségével.
A rendszer képes kezelni a gyalogos átkelési kérelmet, vezérelni az autós és gyalogos lámpákat, valamint automatikusan végrehajtani a lámpák váltását.
A projekt során megismertem az Arduino programozás alapjait, a digitális bemenetek és kimenetek működését, valamint az elektronikai áramkörök felépítését.
