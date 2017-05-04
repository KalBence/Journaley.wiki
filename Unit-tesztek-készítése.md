# Unit tesztek készítése

Alapvetően a projektben megtalálható egy Journaley class library, ami tartalmaz jó néhány megírt tesztet. Ezek a tesztek lényegében a legfontosabb funkciókat tesztelik, így kissé nehéz volt olyan függvényt találni, amit érdemes tesztelni, ezért előfordulthat, hogy helyenként 1-2 teszt általunk megírt teszt egy éles projektbe nem kerülne be, mert nincs rá szükség, de a célunk az volt, hogy kipróbáljuk a különböző tesztelési lehetőségeket, és hogy növeljük a kódlefedettséget.

A projektben már megtalálható tesztek mindig a Microsoft.VisualStudio.TestTool.UnitTesting namespace Assert osztályát és annak metódusait használják. Ennek megfelelően mi is írtunk néhány olyan tesztet, amiben ezt használjuk. Például:

![asd](http://i.imgur.com/PdRihdb.png)

Megjegyzés: A [TestClass()] és [TestMethod()] attribútomakkal kell jelezni a rendszernek, hogy teszt osztályról, illetve teszt metódusról van szó.

A teszteket a Visual Studio-ban a Test fül alatt lehet lefuttatni. Az eredmények a Text Explorerben láthatóak:

![asd](http://i.imgur.com/BHokHch.png)

Megjegyzés: A projektben lévő tesztek egy része nem sikeres. Nem vizsgáltuk, hogy ezek a tesztek miért nem sikeresek.

Utána néztünk néhány .Net-es tesztelési keretrendszernek, amelyek közül az nunit-ot ki is próbáltuk. Az nunit egy olyan teszt keretrendszer, ami a JUnit-ból nőtte ki magát. Nyílt forráskodú, egy élő közösség van mögötte. Nuget package-ként importálható egy projektbe. Fontos, hogy nem csak az NUnit package-t kell letölteni, hanem egy adapter is kell hozzá (szintén nuget package), amivel megtekinthetőek a teszt eredmények. Az NUnit-hoz készült egy GUI, amit nem sikerült beüzemelni, illetve létezik konzolos felülete, de mivel a Visual Studio-ba jól integrálódik, így a test explorer-be is megjelennek a teszt eredmények, így mi is ezt használtuk.

Az Unit jó néhány extra tesztelési feaure-t ad. Ezekközül a TestCase-t próbáltuk ki, ami lehetőséget biztosít arra, hogy ugyanazt a teszt függvényt különböző paraméterekkel (tesztelési esetekkel) futtassuk le. A függvény:

![asd](http://i.imgur.com/iRGX2ce.png)

És a teszt eredménye a Test Explorer-ben:

![asd](http://i.imgur.com/wi0KfmR.png)

Látható, hogy a ToStringTest() metódusnál megjelenik az, hogy a teszt milyen bemeneti paraméterekkel futott le.

Moq:

A moq jelenleg az egyik legkényelmesebb, legtöbbet használt és ajánlott, aktívan fejlesztett mock keretrendszer. Nuget package-ként kell behúzni egy projektbe. Erősen típusos, Fluent API-s szintaktikával használható.



