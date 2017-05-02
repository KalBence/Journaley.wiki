# Kiindulási kódlefedettség VS Enterprise-ban

A Visual Studio beépített code coverage pluginjét felhasználva néztük meg első körben a kódot.
Ezzel a project meglévő tesztjei az alábbi kódlefedettséget biztosították:
![](http://i.imgur.com/XIV4H7E.png)

Ebből látszik, hogy blockokra vetítve **15%**-a lefedett a programnak.

# Kiindulási kódlefedettség OpenCover-rel és ReportGenerator-ral

A kódlefedettséget megnéztük az OpenCover segítségével is, ezután az innen érkező adatokat a ReportGenerator-ral fogyasztható tartalommá alakítottuk.
A teljes mappa a tesztekről itt érhető el: https://drive.google.com/drive/folders/0BxWzvEfSXRS7VWo3cUxJQ3NUUFU?usp=sharing

![](http://i.imgur.com/4zOaZ6p.png)
Ez egy részlet az index fájlból, a kódlefedettség bekarikázva látható.

![](http://i.imgur.com/OtRpwey.png)
Az alábbi képen a Entry osztály lefedettségére láthatunk egy kiragadott részletet.

# Kódlefedettség növelése

![](http://i.imgur.com/5DRz24y.png)
Ezen a képen az látszik, hogy a PListReal() függvényre írt teszt, azt eredményezte, hogy annak a résznek 100% lett a legedettsége.
Ez az egész projektre tekintve azt jelenti, hogy 0.07%-al nőtt a lefedettség :)

***

![](http://i.imgur.com/E0v5jyB.png)
Ezzen látható a ExtractFirsLineTest hozzáadása utánai lefedetség. Látható, hogy a Journaley.Core.Utilities lefedettsége 30.43%-ról  80.87%-ra növekedett. A teljes kódon pedig 0.94% a növekedés
