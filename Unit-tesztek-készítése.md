Unit tesztek készítése

Alapvetően a projektben megtalálható egy Journaley class library, ami tartalmaz jó néhány megírt tesztet. Ezek a tesztek lényegében a legfontosabb funkciókat tesztelik, így kissé nehéz volt olyan függvényt találni, amit érdemes tesztelni, ezért előfordulthat, hogy helyenként 1-2 teszt általunk megírt teszt egy éles projektbe nem kerülne be, mert nincs rá szükség, de a célunk az volt, hogy kipróbáljuk a különböző tesztelési lehetőségeket, és hogy növeljük a kódlefedettséget.

A projektben már megtalálható tesztek mindig a Microsoft.VisualStudio.TestTool.UnitTesting namespace Assert osztályát és annak metódusait használják. Ennek megfelelően mi is írtunk néhány olyan tesztet, amiben ezt használjuk. Például:


