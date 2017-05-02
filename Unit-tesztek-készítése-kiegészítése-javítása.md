# Kiindulás, beépített tesztek
A projekt **kezdeti tesztjei** az alábbi módon alakultak:
![](http://i.imgur.com/aMv8LR4.png)

Ezeket a teszteket megvizsgáltuk, a hibásaknál megpróbáltuk javítani a hibát vagy a tesztet.

# Saját tesztek / meglévők javítása

``namespace Journaley.Test``
 ``{``
 ``    [TestClass()]``
 ``    public class JournaleyPListTest``
 ``    {``
 ``        [TestMethod()]``
 ``        public void InitPListReal()``
 ``        {``
 ``            decimal value = 5;``
 ````
 ``            PListReal pListReal = new PListReal(value);``
 ````
 ``            Assert.AreEqual(pListReal.Value, value);``
 ````
 ``        }``
 ``    }``
 ``}``

Egy új teszt, a PListReal() függvény tesztelésére.
Ezzel a teszttel a lefedettség is nőtt.