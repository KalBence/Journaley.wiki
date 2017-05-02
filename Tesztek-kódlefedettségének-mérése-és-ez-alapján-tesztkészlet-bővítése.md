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