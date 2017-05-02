# Kiindulás, beépített tesztek
A projekt **kezdeti tesztjei** az alábbi módon alakultak:
![](http://i.imgur.com/aMv8LR4.png)

Ezeket a teszteket megvizsgáltuk, a hibásaknál megpróbáltuk javítani a hibát vagy a tesztet.

# Saját tesztek / meglévők javítása

`namespace Journaley.Test`
`{`
    `[TestClass()]`
    `public class JournaleyPListTest`
    `{`
        `[TestMethod()]`
        `public void PListRealConstructor()`
        `{`
            `decimal value = 5;`

            `PListReal pListReal = new PListReal(value);`

            `Assert.AreEqual(pListReal.Value, value);`
        `}`

        `[TestMethod()]`
        `public void PListRealEquals()`
        `{`
            `decimal constructorParameter = 10;`

            `PListReal plistReal1 = new PListReal(constructorParameter);`
            `PListReal plistReal2 = new PListReal(constructorParameter);`

            `Assert.IsTrue(plistReal1.Equals(plistReal2));`
        `}`

    `}`
`}`

Ez a 2 függvény teszt új, a PListTest osztályt teszteli, ezzel is nő a lefedettség.