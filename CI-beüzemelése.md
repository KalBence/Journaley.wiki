**Feladat elvégzője**: Egész csapat, együtt  
**Feladat megoldása**: Appveyor CI-nél beregisztrálás, majd a Settings->Build->Scripts menüponthoz beírtuk a `nuget restore` parancsot, ezután buildelve működött is.  

***

_Feladat elvégzése során_: Első próbálkozásra a Travis CI-t kezdtük el, de ott a Mono build nem működött, ezért váltottunk Apveyor-ra.