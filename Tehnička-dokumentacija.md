# UVOD

Na ovoj stranici biti će prikazana tehnička dokumentacija projekta ZapApp tima CTS. Ova dokumentacija sastoji se od dva temeljna dijela:
* 	Opis specifikacije sustava
* 	Opis dizajna sustava

Opis dizajna sustava sastoji se od različitih dijagrama koji predočuju funkcionalnosti aplikacije.

# SPECIFIKACIJA SUSTAVA

## 1. UVOD
Specifikacija softverskih zahtjeva ili SRS (Software Requirements Specifications) izrađena je prema IEEE Std 830-1998.

### 1.1. SVRHA
Svrha ovog dokumenta je detaljno opisati softverske probleme koje je potrebno riješiti da bismo pojednostavili proces nastajanja softverskog rješenja vezanog uz aplikaciju ZapApp. Specifikacija zahtjeva namijenjena je razvojnom timu i svim budućim korisnicima.

### 1.2. OPSEG
Naziv softvera biti će ZapApp.
Osnovna svrha aplikacije je lakše vođenje evidencije zaposlenika. Aplikacija će sadržavati raspored rada zaposlenika po smjenama te praćenje satnice zaposlenika.
Postojati će tri tipa korisnika: administrator, voditelj odjela te zaposlenik. 
Administratoru je omogućen unos i brisanje zaposlenika sa svim pripadajućim podacima, kao i dodijeljivanje ovlasti voditeljima odjela. Voditelj odjela može popunjavati raspored rada za svoj odjel. Uz to, voditelj odjela zaprima zahtjeve zaposlenika za promjenama u rasporedu te odobrava ili odbija iste. Voditelj može kreirati izvještaje o pojedinom zaposleniku.
Zaposlenici mogu pregledavati raspored unutar svog odjela. Prilikom dolaska na posao i odlaska sa posla zaposlenici se prijavljuju, odnosno odjavljuju. Istu stvar rade prilikom odlaska na pauze i povratka sa pauze. Također mogu zatražiti promjene u rasporedu ukoliko postoji potreba za time. Mogu  pratiti i vlastitu satnicu – vidjeti će trenutni broj dolazaka na posao te koliki je ukupni font sati za tekući mjesec. 
Svi korisnici aplikacije ZapApp imati će pomoć („help“) koju će aktivirati pritiskom tipke F1. Aplikacija ZapApp zahtjeva pripadajuću bazu podataka.

### 1.3. DEFINICIJE, AKRONIMI, KRATICE

<table>
<tr>
<th>Pojam</th>
<th>Definicija</th>
</tr>
<tr><td>ZapApp</td>
<td> Naziv aplikacije</td>
</tr>
<tr><td>Administrator</td>
<td>Voditelj informatike</td>
</tr>
<tr><td>Voditelj odjela</td>
<td>Voditelj odjela u tvrtci</td>
</tr>
<tr><td>Zaposlenik</td>
<td>Svaki zaposlenik tvrtke</td>
</tr>
</table>

### 1.4. REFERENCE
[1] IEEE Software Engineering Standards Committee, “IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements Specifications”, October 20, 1998.

## 2. OPIS APLIKACIJE
### 2.1. PERSPEKTIVA PROIZVODA
Aplikacija ZapApp će uz same funkcionalnosti aplikacije sadržavati i bazu podataka nad kojom će te funkcionalnosti izvršavati. U bazi će biti pohranjeni podaci o zaposlenicima te podaci vezani uz njihovu satnicu, slobodne dane i sl.

### 2.2. FUNKCIONALNOSTI APLIKACIJE
* Unos, brisanje zaposlenika te dodjeljivalje ovlasti istima
* Pregled i popunjavanje rasporeda
* Praćenje dolazaka i odlazaka s posla
* Praćenje odlazaka i dolazaka s pauze
* Slanje zahtjeva
* Generiranje izvještaja

### 2.3. KORISNIČKI ZAHTJEVI
Administrator će imati najveće ovlasti u našoj aplikaciji. Administratora predstavlja voditelj informatike ili sl. u nekoj tvrtci. On ima sve mogućnosti kao i ostali korisnici, a uz to dodaje zaposlenike i daje ovlasti voditeljima odjela. Voditelj odjela ima ovlasti nad zaposlenicima svojega odjela. On im slaže raspored, odobrava ili odbacuje njihove zahtjeve za promjenama te generira izvještaje za njih.
Zaposlenici imaju najmanje ovlasti. Svaki zaposlenik moći će pregledavati isključivo podatke o sebi samome, bilježiti svoje odlaske i dolaske na posao i pauze, te slati neke zahtjeve.

### 2.4. OGRANIČENJA
Naša aplikacija biti će vezana samo uz Windows operacijski sustav i trebat će biti instaliran .NET 4.0 Framework da bi se aplikacija mogla koristiti. 

## 3. SPECIFIČNI ZAHTJEVI
## 3.1. ADMINISTRATOR
Administrator ima sve ovlasti koje imaju zaposlenik i voditelj tima.

### 3.1.1. DODAVANJE/BRISANJE ZAPOSLENIKA
Administrator ima najveće ovlasti u aplikaciji. On jedini može dodavati nove ili brisati postojeće zaposlenike. To radi na način da kod pregleda liste zaposlenika klikne na „Dodaj novog zaposlenika“ i tada unosi podatke o njemu. Kada administrator završi (klikne "Spremi"), podaci se spremaju u bazu. Brisati može na način da klikne na određenog zaposlenika i pritisne gumb „Obriši odabranog zaposlenika“ čime se zaposlenik briše iz baze. 

### 3.1.2. AŽURIRANJE ZAPOSLENIKA
Administrator može ažurirati podatke o zaposleniku na način da odabere zaposlenika u tablici i klikne na gumb "Profil zaposlenika". Otvara se forma za dodavanje novog zaposlenika, ali su već podaci odabranog zaposlenika upisani u textbox-e pa ih je potrebno samo promijeniti. 

### 3.1.3. DODJELA OVLASTI VODITELJIMA ODJELA
Administrator ima mogućnost dodijeliti ovlasti voditeljima odjela. To može učiniti na način da odabere zaposlenika u tablici, u padajućem izborniku odabere željeni odjel i pritiskom na gumb "Postavi voditelja" postavlja odabranog zaposlenika kao voditelja odjela (ako odjel već nema voditelja). Drugi način je u profilu zaposlenika u padajućem izborniku odabrati željeni odjel (padajući izbornik sa odjelima vidljiv je samo u slučaju da je u padajućem izborniku za status zaposlenika odabran "Administrator" ili "Voditelj odjela").

## 3.2. VODITELJ ODJELA
Voditelj ima sve mogućnosti koje ima i zaposlenik.

### 3.2.1. POPUNJAVANJE RASPOREDA
Prije samog popunjavanja, voditelj klikom na "Zahtjevi" može vidjeti zahtjeve zaposlenika za promjenama u rasporedu. Na njemu je da iste uvaži ili odbije. Voditelj popunjava raspored tako da odabere prezime zaposlenika u padajućoj listi te klikne na gumb "Dodaj". Obrisati zaposlenika iz rasporeda može na način da u prikazu rasporeda označi zaposlenika kojega želi obrisati te klikne na gumb "Briši".

### 3.2.2. GENERIRANJE IZVJEŠTAJA
Voditelj odjela može za svakog svog zaposlenika omogućiti generiranje izvještaja klikom na gumb "Generiraj izvještaj". Također, voditelj ima mogućnost grafički prikazati izvještaj za svakog zaposlenika.

## 3.3. ZAPOSLENIK
### 3.3.1. PRIJAVA ZAPOSLENIKA
Svaki korisnik aplikacije mora biti prijavljen. Zaposlenik se klikom na „Prijava“, nakon autentifikacije, prijavljuje u aplikaciju i tada može nastaviti sa radom.

###3.3.2. ODJAVA ZAPOSLENIKA
Svaki prijavljeni zaposlenik može u donjem lijevom kutu glavne forme vidjeti opciju "Odjava" te pritiskom na istu, zaposlenik se odjavljuje i ne može koristiti aplikaciju u potpunosti do ponovne prijave.

### 3.3.3. BILJEŽENJE DOLAZAKA/ODLAZAKA
Svaki zaposlenik putem aplikacije prilikom dolaska na posao prijavljuje dolazak klikom na "Prijavi dolazak", a na kraju prijavljuje odlazak. Tu prijava/odjava se tada pohranjuje u bazu na način da se pohrani vrijeme kad je prijava/odjava izvršena.

### 3.3.4. BILJEŽENJE DOLAZAKA/ODLAZAKA NA PAUZE
Svaki zaposlenik putem aplikacije prilikom odlaska na pauzu prijavljuje odlazak klikom na "Prijavi odlazak na pauzu", a kasnije prijavljuje povratak sa pauze. Tu prijava/odjava odlaska na pauzu se tada pohranjuje u bazu na način da se pohrani vrijeme kad je prijava/odjava pauze izvršena.

### 3.3.5. PREGLED RASPOREDA I SATNICE
Svaki prijavljeni zaposlenik u svakom trenutku može pregledavati vlastiti raspored rada te pratiti trenutno stanje broja dolazaka na posao.

### 3.3.6. SLANJE ZAHTJEVA
Prilikom pregledavanja rasporeda, zaposlenik može poslati zahtjev za promjenama u rasporedu tako da označi termin koji mu ne odgovara, te uz obrazloženje šalje zahtjev koji voditelj odjela prima, te ukoliko ga odobri radi promjene u rasporedu.

### 3.3.7. POMOĆ
Svaki korisnik aplikacije ZapApp će u svakom trenutku pritiskom na tipku F1 imati na raspolaganju pomoć - "help". Ondje će moći pronaći sve informacije o tome kako pravilno koristiti aplikaciju ZapApp.

# OPIS DIZAJNA SUSTAVA

## DIJAGRAM SLUČAJEVA KORIŠTENJA (USE CASE DIAGRAM)
![Dijagram slučajeva korištenja](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/UseCase.jpg)

Dijagram slučajeva korištenja nam pokazuje što aplikacija radi i tko ima kakve uloge. Iz našeg dijagrama slučajeva korištenja možemo vidjeti da naša aplikacija ima tri tipa korisnika: zaposlenik, voditelj odjela i administrator. Važno je naglasiti da voditelj odjela ima sve ovlasti koje ima i zaposlenik, a administrator ima sve ovlasti koje ima i voditelj odjela (a time naravno i ovlasti zaposlenika).
Svaki slučaj korištenja u aplikaciji ZapApp uključuje autentifikaciju. Znači, samo prijavljeni korisnici mogu koristiti našu aplikaciju. 
Administrator jedini može dodavati/brisati/ažurirati zaposlenike te dodjeljivati ovlasti voditeljima odjela.
Voditelj odjela (prema ranije navedenom i administrator) može popunjavati raspored te generirati izvještaje. Pod popunjavanjem rasporeda podrazumijeva se i pregled zahtjeva zaposlenika za promjenama.
Zaposlenik (a tu pripadaju svi prijavljeni korisnici) može pregledavati raspored i vlastitu satnicu. To proširuje slučaj slanje zahtjeva. Naime, ukoliko zaposleniku ne odgovara raspored, on može zatražiti promjene u rasporedu. Također, zaposlenik bilježi dolaske na posao i odlaske sa posla, kao i na pauze. 
## DIJAGRAMI AKTIVNOSTI
(1. Mateo Tišljar)
(2. Filip Strunjak)
(3. Petar Crnjak)

### 1.1. Prijava zaposlenika

![Prijava zaposlenika](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/Prijava%20zaposlenika.jpg)

Nakon prikaza glavne forme aplikacije, korisnik ima opciju za prijaviti se na sustav. Klikom na gumb "Prijava" otvara nam se forma "FrmPrijava" te zaposlenik mora unijeti korisničko ime i lozinku. Prilikom otvaranja forme, dohvaćaju se podaci iz baze i spremaju se u listu. Nakon što je korisnik unio podatke, prolazi se kroz listu zaposlenika i provjerava da li postoji zaposlenik sa unesenim korisničkim imenom i lozinkom, odnosno poziva se metoda za provjeru. Ako postoji takav zaposlenik kao objekt u listi, on se šalje kao parametar formi "FrmMain" te se prijavljuje u sustav i otvara forma "FrmMain" a postojeća se zatvara. Ako ne postoji zaposlenik s unesenim korisničkim imenom i lozinkom, prikazuje se pogreška u labeli o netočnom unosu i korisnika se traži ponovni unos korisničkih podataka. 



### 1.2. Dodavanje/brisanje/ažuriranje korisnika

![Dodavanje/brisanje/azuriranje korisnika](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/Dodavanje_azuriranje_zaposlenika.jpg)

Funkcionalnost za dodavanje/brisanje/ažuriranje korisnika ima samo administrator. Nakon pokretanja forme "FrmZaposlenici", dohvaćaju se podaci iz baze i spremju u liste. Administrator ima opciju za ispis svih zaposlenika, a to radi odabirom opcije "Lista zaposlenika". Šalje se SQL SELECT upit bazi i dohvaćaju se svi zaposlenici. Nakon toga, odabirom zaposlenika (retka u tablici), administrator može obrisati, ažurirati podatke ili postaviti kao voditelja odabranog zaposlenika. Odabirom "Dodaj novog zaposlenika" otvara nam se forma "FrmDodavanjeZaposlenika" u koju unosimo podatke o zaposleniku. Pritiskom na gumb "Spremi" provjeravaju se uneseni podaci o zaposleniku i odjelu i ako su uneseni podaci ispravnog formata, zaposlenik se dodaje u listu i sprema se u bazu. Ako administrator odabere zaposlenika u tablici i pritisne gumb "Profil zaposlenika" dohvaćaju se podaci o zaposleniku i on se kao objekt šalje kao parametar kontruktoru forme "FrmDodavanjeZaposlenika" samo se otvaranjem te forme sa prenesenim parametrom zaposlenika, popunjavaju textboxi sa podacima prenesenog zaposlenika. Administrator može promijeniti željene podatke i pritiskom na gumb "Spremi" provjeravaju se uneseni podaci i ako su dobrog formata, ažurira se zaposlenik u listi i nakon toga se ažurira i u bazi. Pojavljuje se poruka o uspješnosti ažuriranja zaposlenika, te se zatvara trenutna forma i otvara se ponovno forma "FrmZaposlenici" sa osvježenim prikazom zaposlenika.

###1.3. Dodjela ovlasti

![Dodjela ovlasti](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/Postavljanje%20voditelja.jpg)

Administrator ima mogućnost dodjeljivanja ovlasti zaposlenicima. Dodjeljuje im ovlasti voditelja nekog odjela. To radi na taj način da nakon inicijaliziranja forme "Zaposlenici", odabire opciju za prikazivanje liste zaposlenika i odjela. Odabirom na tu opciju, generira se SQL upit i šalje se bazi. Iz baze se dohvaćaju podaci i prikazuju u formi. Administrator tada odabire zaposlenika kojeg želi postaviti za voditelja, odabere odjel u padajućem izborniku i pritisne gumb "Postavi za voditelja odjela". Prolazi se kroz listu zaposlenika i ako je neki od zaposlenika već voditelj odabranog odjela, pokazuje se poruka, te administrator mora odabrati neki drugi odjel (ili zaposlenika koji je voditelj tog odjela, maknuti s te pozicije). Ako taj odjel nema voditelja, voditeljem postaje odabrani zaposlenik. Ako on postaje voditelj odjela, njegov status se mijenja u "Voditelj odjela" pa se moraju ažurirati podatki o zaposleniku o odjelu i statusu korisnika. Podaci u listi se ažuriraju i podaci zaposlenika se ažuriraju u bazi. Prikazuje se poruka o uspješnom postavljanju zaposlenika kao voditelja, te se nakon toga osvježavaju podaci u tablici. 


###1.4. Odjava zaposlenika 

![Odjava zaposlenika](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/Odjava%20zaposlenika.jpg)

Dok je zaposlenik prijavljen u sustav, naravno da je moguća i odjava sa sustava bez da se aplikacija zatvori i ponovno pokrene. Da bi se zaposlenik odjavio sa sustava, pritiskom na gumb "Odjava" inicijalizira se nova glavna forma bez parametara za prijavljenog korisnika u konstruktoru, te se na taj način odjavio sa sustava i ne može koristiti funkcionalnosti sustava bez ponovne prijave. 


### 2.1. Popunjavanje rasporeda

![Popunjavanje rasporeda ad](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/Popunjavanje%20rasporeda.jpg)

Kada voditelj odjela popunjava raspored, prvo treba aktivirati formu "Raspored". Tada se ista forma inicijalizira i prikazuje. Voditelj može odabrati opciju prikaza zahtjeva za promjenama. Ukoliko odabere tu opciju, prikazuje se forma "Zahtjevi". Ondje voditelj pregledava zahtjeve i nakon toga kreće sa popunjavanjem rasporeda. Ako pak korisnik ne odabere opciju pregleda zahtjeva, odmah kreće sa popunjavanjem rasporeda. Voditelj može dodavati ili brisati zaposlenike iz rasporeda. Kada završi, forma se dealocira i aktivnost popunjavanja rasporeda završava.

### 2.2. Bilježenje dolazaka

![Bilježenje dolazaka ad](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/Bilje%C5%BEenje%20dolazaka.jpg)

Kod bilježenja dolazaka na posao, zaposlenik prvo klikom na gumb aktivira formu "EvidencijaDolazaka". Nakon što se forma prikaže, zaposlenik odabire opciju "Prijava dolaska/prijava odlaska". Prilikom prijave dolaska, zaposlenik će imati opciju "Prijava dolaska", a kada je prijavljen i kada odlazi sa posla, prikazati će mu se samo opcija "Prijava odlaska". Kada zaposlenik odabere opciju prijave/odjave, taj podatak se sprema u bazu zajedno s vremenom kad je to učinjeno. Nakon toga se generira poruka korisniku da je prijava/odjava uspješno izvršena. Kad je sve gotovo, forma se dealocira.

### 2.3. Bilježenje pauza

![Bilježenje pauza](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/Bilje%C5%BEenje%20pauza.jpg)

Dijagram aktivnosti bilježenje pauza nije potrebno detaljno objašnjavati jer je gotovo identičan dijagramu aktivnosti bilježenje dolazaka. Jedina razlika između ta dva dijagrama jest to da kod bilježenja pauza zaposlenik odabire opciju odlazak na pauzu/dolazak sa pauze. Njegov odabir se, kao i kod prethodnog dijagrama, sprema u bazu s vremenom kad je prijava/odjava izvršena. Za implementaciju se također koristi forma "EvidencijaDolazaka".

### 3.1. Pregled rasporeda i satnice

![Pregled rasporeda i satnice](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/Pregled%20rasporeda%20i%20satnice.jpg)

Svaki zaposlenik može pregledavati svoj raspored rada i stanje satnice. Na početku klikom na gumb aktivira se forma "Raspored" koja se inicijalizira. Tada se ta forma prikazuje nakon čega zaposlenik ima mogućnost da odabere satnicu. Nakon odabira satnice forma "Satnica" se inicijalizira i generira se SQL upit bazi podataka. Slijedi prikaz forme "Satnice" te se na kraju dealocira forma "Raspored" i forma "Satnica".

### 3.2. Slanje zahtjeva

![Slanje zahtjeva](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/Slanje%20zahtjeva.jpg)

Slanje zahtjeva za promjenom termina u rasporedu se nadovezuje na prethodni dijagram. Naime, prilikom pregleda rasporeda zaposlenik može poslati zahtjev za promjenu termina. Na samom početku zaposlenik klikom na gumb pokrene formu "Raspored" koja se inicijalizira i prikaže. Tada se javlja mogućnost da zaposlenik označi termin u rasporedu koji mu ne odgovara i napiše obrazloženje. Tada se taj zahtjev upisuje u bazu čime se generira poruka zaposleniku i šalje kao potvrda da je uspješno poslan zahtjev. Nakon toga se forma "Raspored" dealocira čime završava proces "Slanje zahtjeva".

### 3.3. Generiranje izvještaja

![Generiranje izvještaja](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/Generiranje%20izvje%C5%A1taja.jpg)

Kada voditelj odjela želi generirati izvještaj nekog zaposlenika dovoljno je da da pritiskom gumba aktivira formu "Zaposlenici". Ta se forma inicijalizira i prikaže se forma "Zaposlenici". Nakon toga voditelj mora unijeti nekog zaposlenika  za kojeg želi generirati izvještaj. To dovodi do generiranja SQL upita bazi podataka iz koja provjerava da li zaposlenik postoji, te ako ne postoji prikaže se poruka o greški i ponovo vrača na unos zaposlenika. Ako je pak zaposlenik u bazi pronađen tada se prikazuje izvještaj za unesenog zaposlenika i može se također zatražiti da se taj izvještaj prikaže u grafičkom obliku. Prikazom izvještaja automatski se šalje poruka onom zaposleniku za kojeg je voditelj odjela zatražio izvještaj. Zadnji korak je dealociranje obrasca "Zaposlenici". 
## DIJAGRAM KLASA

![Dijagram klasa](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/ZapAppCD.jpg)

Dijagram klasa izrađen je po principu troslojne arhitekture i stoga se sastoji od tri dijela:

**1) Sloj prezentacije**

U sloju prezentacije nalaze se klase za forme koje služe za prikaz podataka korisniku i prikupljanje podataka od korisnika. U našem slučaju to su klase: FrmMain,  FrmZaposlenici, FrmPrijava, FrmDodavanjeZaposlenika, FrmZahtjevi, FrmEvidencijaDolazaka, FrmRaspored i FrmIzvjestaji. Kod navedinih klasa je bitno da prikažu podatke korisniku ili mogu prikupiti ulazne podatke.

**2) Sloj obrade**

U sloju obrade, prikazuje se neka sprecifična funkcionalnost aplikacije. U našem slučaju bi to bila prijava dolaska na posao, odlaska s posla, prijava pauze i vraćanje s pauze. To nam omogućuju forma FrmEvidencijaDolazaka i FrmRaspored. 

**3) Sloj upravljanja podacima**

Sloj upravljanja podacima sadrži klasu BazaPodataka. Ta klasa je zadužena za komunikaciju s bazom podataka. Ovu klasu koristi većina klasa i formi (sve osim Izvještaji) kako bi se podaci o entitetima mogli dohvaćati iz baze podataka i spremati u istu. 


## ERA model

![ERA model](https://github.com/mateotisljar/pi_projekt/blob/master/Slike/ERAModel.jpg)

U našoj bazi podataka imamo glavni entitet "Zaposlenici". Na njega se nadovezuju ostali entiteti koji ga nadopunjuju. Entitet "Zaposlenici" sadrži atribute koji ga opisuju, poput korisničkog imena, lozinke, telefona i OIB-a koji predstavlja primarni ključ. Svaki zaposlenik ima svoj status koji je zapisan u tablici "statusZaposlenika". Između njih je veza jedan naprema više što znači da zaposlenik može imati jedan status dok neki status može imati više zaposlenika. Da bi zaposlenicima znali odrediti koliko su radili napravili smo novu tablicu "EvidencijaDolazaka". U njoj se nalaze informacije o vremenu od kad do kad je netko radio te nam to omogućava da lako napravimo izračun broja odrađenih sati za nekog zaposlenika. U tablici "EvidencijaDolazaka" nalazi se vanjski ključ na tablicu "Tipovi". Tablica "Tipovi" sadrži podatke o tipu zapisa u tablici "Evidencija dolazaka", odnosno prikazuje je li zaposlenik odabrao opciju "Dolazak na posao", "Odlazak sa posla" ili nešto treće. Tablica "Raspored" sadrži podatke kao što je datum kada zaposlenik radi i naravno atribut "smjena" da znamo tko sve radi koju smjenu. Ovdje imamo povezivanje s entitetom "Zaposlenici" više naprema više pa moramo imati pomoćnu tablicu "Zaposlenici_raspored". Pošto je jako bitno da se svaki zaposlenik drži svojeg rasporeda tu dolazi do situacija kada je nekom zaposleniku potreba promjena u rasporedu. Da bi to omogućili dodajemo tablicu "Zahtjevi" gdje će nam biti upisano koji zaposlenik (njegov primarni ključ) i za koji raspored (isto primarni ključ) su podnijeli zahtjev za promjenom rasporeda. Ovdje je jasno da svaki zaposlenik može poslati više zahtjeva dok je bitno da svaki zahtjev odgovara samo jednom zaposleniku, pa se točno vidi tko što hoće. Isto tako u zahtjevima može biti sadržano više rasporeda tako da damo mogućnost da svi mogu zatražiti promjene, koji god dan ili smjenu da rade. No to nas dovodi do toga da moramo zabraniti da na svakom zahtjevu bude više rasporeda, nego samo jedan. Tako imamo jednostavnu formu gdje svaki zahtjev ima svoj primarni ključ i točno dva vanjska ključa. Prvi koji predstavlja entitet "Raspored" a drugi koji predstavlja entitet "Zaposlenici". Još nam samo preostaje jedna jednostavna tablica naziva "Odjeli". Tu ćemo zapisivati sve odjele koje imamo u nekoj tvrtki i onda neki odjel (npr. skladište) možemo povezati sa više zaposlenika dok svaki zaposlenik može pripadati samo jednom odjelu. Naša baza podataka nam prvenstveno pomaže zapisivati sve podatke o svakom zaposleniku i onda omogućiti da lako za svakog znamo određene podatke poput evidencije dolazaka, rasporeda ali i zahtjeva za promjenom rasporeda ako ga je isti zatražio.
