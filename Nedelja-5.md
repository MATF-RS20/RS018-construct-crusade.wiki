
**Ove nedelje sam:**

Aca:
- ubacio muziku
- animirao sam vatrenu kuglu i napravio kolizije sa robotom koje skidaju 10 hp
- animirao sam da izgleda bolje kad skace (plasma booster animation)
- refactorisao platforme i enkapsulirao ih - sad su ziva vatra
- refaktorisao sam nacin pomeranja sad koristimo jedan int a ne 4 bool-a
- izdvojio sam iscrtavanje traga prilikom skakanja u poseban fajl - koji se nadam da niko nece da gleda :D
- animirao sam napade za robota - laser i Potkovicu(energetsku Potkovicu? ne znam - aktivira se na q) 
- nasao predstavu health-a i mane za robota i imp-a i implementirao ih
- dodao animaciju umiranja za impa, robota
- dodao gomilu platoformi za nivo 1 - ali ima tu jos da se gradi
- dodao nasumicno generisanje impova na odredjenim platformama
- refaktorisao EnemyClass - razdvojio je na dva dela RealEnemyClass i EnemyClass 
- EnemyClass ima funkciju koja se izvrsava u odvojenom threadu koja radi sve animacije. U EnemyClass je takodje skladiste za sve okvire koje isecamo sa spritesheetova
- RealEnemyClass u sebi sadrzi sprite od nekog neprijatelja i sve informacije o njemu(hp, lokaciju itd)

Beka:
- upoznala se sa dosadasnjim kodom
- nacrtala Cleopatru - u mestu, kretanje levo desno, napad
- vecinu toga sam i animirala
- prebacila Cleopatru iz posebne klase (ciju funkciju animacije bi pokretao zaseban tred) u instancu klase EnemyClass, ciji ce objekti biti animirani kroz isti tred

Lea:
- upoznala se sa dosadasnjim kodom
- napravila sam platforme za nivo 2 
- animirala sam raptora - udarac repom

**Plan za sledecu nedelju:**

Aca:
- ubacivanje jos neprijatelja
- ulepsavanje nivoa 

Beka:
- crtanje i animacija napada i smrti Cleopatre
- ubacivanje jos 2 neprijatelja

Lea:
- zavrsavanje platformi
- zavrsetak animacije raptora

**Trenutni izgled igrice:**


![I went down down down](https://github.com/MATF-RS20/RS018-construct-crusade/blob/master/Screenshots/week_5_state.gif)