## 1. Nedelja (5.11.2018. - 11.11.2018.)
![1. nedelja](https://github.com/MATF-RG18/RG16-mozaik/blob/master/wiki_files/report_screenshots/01.png)
### Urađeno
* Dodat CMake build system.
* Postavljen sistem prozora uz GLFW.
* Dodati baferi za tačke i elemente.
* Dodati atributi pozicije i boje.
* Dodati shader-i za tačke i fragmente.
* Dodata mreža u XY-ravni.
* Dodate matrice transformacija modela, prikaza i projekcije.
* Napisana funkcija za generaciju oktanta sfere koristeći trougao i normalizaciju vektora udaljenosti između centra i tačke sfere.
* Dodata sfera sa koje će se birati boja (biranje boje nije implementirano).
* Dodata funkcija u shader tačaka koja računa boju sfere na osnovu ugla između pozitivnog dela X-ose i vektora predstavnika te tačke.
* Dodat osnovni okvir za reagovanje na događaje tastature.
### Planirano za narednu nedelju
* Poboljšan prikaz mreže.
* Kretanje "oka" kroz prostor uz pomoć događaja tastature
* Rotacija kamere na osnovu događaja kretanja pokazivača.
* Ograničenje kretanja i rotacije oka.
* Još stvari.

## 2. Nedelja (12.11.2018. - 18.11.2018.)
![2. nedelja](https://github.com/MATF-RG18/RG16-mozaik/blob/master/wiki_files/report_screenshots/02.png)
### Urađeno
* Dodato translativno kretanje kamere kontrolisano tastaturom. Kretanje je srazmerno proteklom vremenu (nezavisno je od broja frejmova po sekundi). Kretanje je relativno usmerenju kamere.
* Dodato rotaciono kretanje kamere kontrolisano pokazivačem.
* Generisanje sfere (kroz kretanja trouglova) je pomereno iz glavne petlje u samu funkciju generisanja, zarad poboljšanja učinka.
* Dodata refleksija sfere.
* Dodata callback funkcija koja registruje pritiskanje dugmića miša.
* Dodat "nišan".
### Planirano za narednu nedelju
* Funkcionalnost iscrtavanja poligonalne linije.
* Prepoznavanje preseksa poligonalne linije.

## 3. Nedelja _(kolokvijumska)_ (19.11.2018. - 25.11.2018.)
![3. nedelja](https://github.com/MATF-RG18/RG16-mozaik/blob/master/wiki_files/report_screenshots/03.png)
### Urađeno
* Dodata jednačina za presek prave i `z = 0` ravni.
* Dodata klasa za iscrtavanje poligonalnije linije.
* Omogućeno iscrtavanje po `z = 0` ravni.
### Planirano za narednu nedelju
* Prepoznavanje preseksa poligonalne linije.
* Izdvajanje svih objekata u klase i korišćenje OOP paradigme.

## 4. Nedelja (26.11.2018. - 2.12.2018.)
### Urađeno
* Napravljena klasa koja je osnova svim oblicima.
* Oblici (mreža, sfera...) su iz svojih zasebnih datoteka prebačeni u zasebne klase, koje nasleđuju klasu osnovnog oblika.
* Napravljen "Upravljač oblicima" koji se bavi baferovanjem i iscrtavanjem oblika.
### Planirano za narednu nedelju
* Prepoznavanje preseks poligonalne linije.

## 5. Nedelja (3.12.2018. - 9.12.2018.)
Ove nedelje nije ništa urađeno, radi se na algoritmu koji prepoznaje poligone nastale presecima duži, koji je još uvek u razvoju.

### Planirano za sledeću nedelju
* Funkcija za prepoznavanje preseka duži (korišćenjem sistema linearnih jednačina i Kramerovog pravila).
* Funkcija koja će na osnovu tačaka i preseka, pretragom nalik na BFS da pronalazi zatvorene preseke duži.

## 6. Nedelja (10.12.2018. - 16.12.2018.)
### Urađeno
* Započet rad na algoritmu, koji je opisan u vikiju.
* Dodato Kramerovo pravilo
* Dodate strukture podataka koje će se koristiti u algoritmu. 
* Funkcionalnost izdcojena u zasebnu klasu. 
### Planirano za sledeću nedelju
* Nastavak razvoja algoritma

## 7. Nedelja (17.12.2018. - 23.12.2018.)
Ove nedelje nije ništa objavljeno, zbog komplikacija pri razvoju algoritma.
### Planirano za sledeću nedelju
* Dalji razvoj algoritma.

## 8. Nedelja (24.12.2018. - 31.12.2018.)
### Urađeno
* Projekat izmenjen tako da poligoni više nisu crtani od strane korisnika, već su unapred definisani, u obliku mreže kvadrata u ravni (zbog kompleksnosti potrebnog algoritma).
* Kod počišćen i dodatno komentarisan.
* Dodata klasa "Pločice" kao još jedan Oblik.
* Dodatno uređena Shape klasa, tako da ima parametre konstruktora koje klase koje je nasleđuju moraju proslediti.
* Dodat kod u fragment shader koji odbacuje sve fragmente koji su crne boje (crna boja označava invalidni fragment).
* Popravljeno biranje boje (pre ovogs, boja je greškom uzimana sa "nišana" koji je svakako beo) 
* Omogućeno bojenje kvadrata (pločica) bojom izabranom sa sfere.
