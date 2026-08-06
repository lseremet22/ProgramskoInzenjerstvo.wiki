## 1. Uvod
### 1.1. Svrha
Ovaj dokument služi kao specifikacija programskih zahtjeva za program namijenjen olakšanju i unapređenju poslovanja rent-a-car servisa. Sam dokument kao i sva poglavlja koja obuhvaća izrađeni su na temelju korisničkog zahtjeva same tvrtke koja naručuje izradu programa.
Dokument je namijenjen svima koji će raditi na izradi programskog rješenja, što između ostalih uključuje programere, dizajnere, menadžere i testere.

### 1.2. Opseg
Prilikom poslovanja rent-a-car servisa iz ponude se iznajmljuju osobna, putnička i teretna vozila te limuzine. Korištenjem trenutnog načina rada koji se temelji na Excel tablicama dolazi do potencijalnih preklapanja u terminima iznajmljivanja te je teško pratiti koliko je puta određeno vozilo iznajmljeno i njegova isplativost u ekonomskom smislu. <br>
Prema problemu koji je opisan od strane naručitelja sustav mora imati mogućnost evidencije voznog parka. Ovdje se jasno mora moći vidjeti podatke o svakom vozilu poput naziva, marke, datuma posljednje registracije, početno stanje kilometara svake godine, godište, broj registracije, vrsta goriva, potrošnja te se svako vozilo mora moći svrstati u jednu od 4 kategorije (osobno, vozilo, putnički kombi i limuzina). Važno je da sustav vodi računa o terminima rezervacije vozila koja se mogu rezervirati po danu ili satu. Sva vozila potrebno je servisirati jednom godišnje što bi program morao biti u mogućnosti samostalno istaknuti mjesec dana prije isteka registracije, pri čemu se mora jasno vidjeti nemogućnost rezervacije vozila dok je na servisu.<br>
Tijekom procesa davanja vozila u najam potrebno potrebno je evidentirati podatke o osobi koja rezervira samo vozilo te period na koji se to odvija. Prilikom zaprimanja vozila koje je bilo u najmu također je potrebno zabilježiti broj pređenih kilometara, stanje u kojem je ono vraćeno, potencijalno popisati moguća oštećenja i obračunati cijenu usluge ovisno o tome je li vozilo bilo iznajmljeno po danu ili satu.
Zbog prethodno navedenih faktora predlažemo izradu novog programskog rješenja imena Rentacario. Ovaj proizvod zamijenio bi nepouzdane i komplicirane Excel tablice, čime bi značajno olakšao rad zaposlenicima i smanjio mogućnost pogreške. Sustav će imati dvije uloge koje označavaju zaposlenika i voditelja servisa koji u odnosu na zaposlenika ima pristup financijama poslovanja radi lakšeg upravljanja i nadzora, kao i mogućnost postavljanja cijene goriva. <br>
Na kraju je moguće provjeriti evidenciju ukupnog korištenja svakog vozila tijekom određenog vremenskog perioda te godišnju financijsku računicu novčanog toka svakog vozila u obliku ukupne cijene najma umanjenu za cijenu goriva i servise koji se obračunavaju prema iznosima u Tablici 1.

<sub>Tablica 1. Cjenik servisa za pojedine tipove vozila<sub>
Vrsta vozila | Cijena servisa u eurima
-|-
Osobno vozilo | 300
Putnički kombi | 550
Teretni kombi | 475
Limuzina | 950

### 1.3. Definicije, akronimi i skraćenice
Pozicija - mjesto na kojem radi djelatnik, može biti zaposlenik ili voditelj.<br>
Tip vozila - može biti osobno vozilo, limuzina te putnički ili teretni kombi.<br>
Vrsta rezervacije - je li vozilo iznajmljeno po satu ili danu, o čemu ovisi cijena najma.<br>
Stanje vozila - parametar koji govori o tome je li vozilo vraćeno u stanju u kakvom je iznajmljeno te nudi mogućnost komentara za opis oštećenja.<br>

### 1.4. Reference
“830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998.
[Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841

### 1.5. Struktura dokumenta
Raspored tema po poglavljima dokumenta:
* Poglavlje 2 - stavljamo programski proizvod **Rentacario** u primjer stvarnog poslovanje te opisujemo kako se u njega uklapa. Ovdje se naglasak stavlja na način na koji ga zaposlenici koriste ovisno o poziciji koju obnašaju. Ističemo funkcije koje se mogu obavljati kroz programski proizvod kao i potencijalna ograničenja prilikom svakodnevnog rada koji se relativno sažeto objašnjava.
* Poglavlje 3 - nedvosislena i jasna definicija funkcionalnih zahtjeva koja omogućuje razvoj programskog rješenja kako bi se udovoljilo korisničkim zahtjevima i naručiteljivim očekivanjima.
* Poglavlje 4 - definicija nefunkcionalnih zahtjeva koji se uzimaju u obzir prilikom planiranja i izrade **Rentacario** programskog rješenja
* Poglavlje 5 - skica grafičkog sučelja koja objašnjava način interakcije s korisnikom

## 2. Općeniti opis
### 2.1. Perspektiva proizvoda
Programsko rješenje Rentacario predstavlja samostalno programsko rješenje koje zamjenjuje postojeće Excel tablice. Svaka instanca programa izvoditi će se izravno na osobnom računalu zaposlenika koji će imati nešto drugačije ovlasti i mogućnosti ovisno o poziciji na kojoj radi. Zbog potrebe za uvidom u podatke koji moraju biti redovito ažurirani i dostupni u svakom trenutku svakom zaposleniku, relacijska baza podataka se će se nalaziti na odvojenoj lokaciji. Ovakva organizacija omogućava i zaštitu od gubitka podataka, kao i nadzor kvalitete rada i učinkovitosti zaposlenika.<br> 
O svim pojedinostima rada programskog rješenja poput hardvera i komunikacijskih protokola brinut će operacijski sustav Windows 11 kompatibilan s C# i .NET tehnologijom.

### 2.2. Funkcije proizvoda
Funkcionalnosti koje korisnici očekuju od Rentacario programskog rješenja:
* Prikaz godišnjeg financijskog izvještaja vozila
* Evidencija podataka prilikom rezervacije vozila
* Evidencija podataka prilikom povrata vozila
* Provjera potrebe za servisom vozila
* Prikaz podataka o dostupnosti vozila za rezervaciju
* Prikaz svih podataka o vozilu
* Promjena podataka vozila
* Statistički prikaz korištenja vozila
* Unos cijene goriva
* Ograničenje pristupu financijskim podacima

### 2.3. Karakteristike korisnika
Rentacario će uglavnom koristiti zaposlenici prilikom zaprimanja rezervacija i prihvaćanja automobila pri zatvaranju rezervacija. Svi zaposlenici posjeduju osnovnu ili srednju razinu informatičke pisemnosti budući da su prije radili sa Excel tablicama. Oni će imati ulugu "zaposlenik" te će imati određene restrikcije u odnosu na voditelja s ulogom "voditelj". Za razliku od zaposlenika, voditelj će moći pregledavati financijske tokove, isplativost pojedinog automobila kroz tekuću ili neku od promatranih prethodnih godina. Također će moći korigirati cijenu goriva prema tržišnim tokovima te se za njega također očekuje osnovna ili srednja razina informatičke pismenosti.<br>
Razlike u dozvolama između zaposlenika i voditelja biti će osigurane tako što će se od svakog zaposlenika tražiti da se prijavi svojim korisničkim podacima.

### 2.4. Ograničenja
Softversko riješenja mora obrađivati osjetljive podatke poput podataka o korisnicima koji iznajmljuju automobile. Osobni podaci poput OIB-a, imena i prezimena klijenata moraju biti zaštičeni, zbog čega se prilikom svakog korištenja Rentacario programa treba prijaviti u sustav. Također je važno da zaposlenik nema uvid u financijske tokove ako se ne radi o voditelju što se također osigurava traženjem prijave zaposlenika pri svakom korištenju programa.<br>
Kako se radi o modernim račuinalima koja koriste Windows 11 razumno je pretpostaviti kako ne postoje hardverska ograničenja za korištenje programa. Jedino potrebno ograničenje je očekivana osnovna razina informatičke pismenosti korisnika, zbog čega sustav mora biti jednostavan za korištenje.

### 2.5. Pretpostavke i ovisnosti
Tijekom izrade programskog rješenja nisu očekivane nikakve promjene u poslovanju koje bi zahtjevale promjenu ovog dokumenta pa samim time i načina izrade programa. Osim toga cijene servisa po tipovima pojedinog vozila smatraju se konstantnima. Parametar podložan promjenama je cijena goriva na što treba obratiti pažnju.

### 2.6. Ostalo
Nema potrebe za dodatnim napomenama.

## 3. Specifični funkionalni zahtjevi

**Identifikator** | **FZ-1**
-|-
**Zahtjev** | Prikaz godišnjeg financijskog izvještaja vozila
**Obrazloženje** | Prilikom nadzora poslovanja voditelj mora moći provjeriti isplativost svakog pojedinog vozila. Isplativost se računa kao ukupna količina zarade od iznajmljivanja vozila umanjena za cijenu goriva i servisa.
**Način provjere** | Ukupna svota mora odgovarati zaradi umanjenoj za cijenu goriva i servisa vozila
**Prioritet [1-5]** | 3
**Zahtjev** | Voditelj rent-a-car servisa

**Identifikator** | **FZ-2**
-|-
**Zahtjev** | Pregled ukupnog korištenja pojedinog vozila u promatranom vremenskom periodu
**Obrazloženje** | Voditelj treba u svakom trenutku moći vidjeti koliko je često iznajmljen koji automobil da može poslovanje prilagoditi zahtjevima i očekivanjima korisnika.
**Način provjere** | Prikazani podaci moraju odgovarati onima koji su upisani u bazu podataka.
**Prioritet [1-5]** | 3
**Zahtjev** | Voditelj rent-a-car servisa

**Identifikator** | **FZ-3**
-|-
**Zahtjev** | Unos cijene goriva
**Obrazloženje** | Voditelj mora imati osiguranu formu za unos cijene goriva po litri kako bi se FZ-1 mogao ispravno obračunati.
**Način provjere** | Unesena cijena mora biti ažurirana u bazi podataka.
**Prioritet [1-5]** | 2
**Zahtjev** | Voditelj rent-a-car servisa

**Identifikator** | **FZ-4**
-|-
**Zahtjev** | Evidencija podataka o rezervaciji
**Obrazloženje** | Tijekom rezervacije potrebno je zabilježiti podatke o korisniku koji preuzima vozilo i periodu na koje se ono rezervira.
**Način provjere** | U bazi podataka su jasno zabilježeni svi uneseni podaci.
**Prioritet [1-5]** | 2
**Zahtjev** | Voditelj i zaposlenici rent-a-car servisa

**Identifikator** | **FZ-5**
-|-
**Zahtjev** | Naplata troškova iznajmljivanja
**Obrazloženje** | Pri povratu vozila bilježi se novo stanje kilometara i stanje u kojem je vozilo vraćeno iz čega se računa cijena koju treba naplatiti.
**Način provjere** | Točan izračun svote koju klijent treba platiti rent-a-car servisu i spremljeni podaci u bazu.
**Prioritet [1-5]** | 2
**Zahtjev** | Voditelj i zaposlenici rent-a-car servisa

**Identifikator** | **FZ-6**
-|-
**Zahtjev** | Pregled dostupnosti vozila
**Obrazloženje** | Prilikom svakodnevnog rada zaposlenici bilježe brojne rezervacije. Ovdje se daje jednostavan pregled dostupnih vozila što onemogućuje dvostruke rezervacije, kao i rezervacije automobila koji su trenutno na servisu.
**Način provjere** | Istaknuti automobili koji su trenutno dostupni za iznajmljivanje i onemogućeno iznajmljivanje nedostupnih.
**Prioritet [1-5]** | 2
**Zahtjev** | Voditelj i zaposlenici rent-a-car servisa

**Identifikator** | **FZ-7**
-|-
**Zahtjev** | Isticanje vozila koje treba servisirati
**Obrazloženje** | Kako vozilima ne bi istekla registracija prije nego su servisirana, sustav ističe sve automobile koje treba servisirati u narednih mjesec dana.
**Način provjere** | Istaknuti automobili kojima registracija ističe u narednih mjesec dana.
**Prioritet [1-5]** | 3
**Zahtjev** | Voditelj i zaposlenici rent-a-car servisa

**Identifikator** | **FZ-8**
-|-
**Zahtjev** | Unos podataka o vozilu
**Obrazloženje** | Forma koja omogućuje unošenje podataka o vozilu. Unose se podaci o nazivu, marki, datumu poslijednje registracije, početno stanje kilometara u tekućoj godini, godište, broj registracijske oznake, vrsta gotiva, potrošnja u litrama po 100 kilometara te kategorija.
**Način provjere** | Na popisu vozila mora biti dodano uneseno vozilo sa svim prethodno navedenim parametrima.
**Prioritet [1-5]** | 2
**Zahtjev** | Voditelj i zaposlenici rent-a-car servisa

**Identifikator** | **FZ-9**
-|-
**Zahtjev** | Pregled podataka o vozilu
**Obrazloženje** | Ispis spremljenih podataka o vozilu. Prikazuju se podaci o nazivu, marki, datumu poslijednje registracije, početno stanje kilometara u tekućoj godini, godište, broj registracijske oznake, vrsta gotiva, potrošnja u litrama po 100 kilometara te kategorija.
**Način provjere** | Prikaz svih prethodno navedenih podataka o vozilu koje promatramo.
**Prioritet [1-5]** | 3
**Zahtjev** | Voditelj i zaposlenici rent-a-car servisa

**Identifikator** | **FZ-10**
-|-
**Zahtjev** | Autentifikacija korisnika
**Obrazloženje** | Sustav omogućuje rad samo registriranim korisnicima. Prilikom registracije automatski se prepoznaje pozicija na kojoj pojedini djelatnik radi prema čemu mu se dodjeljuju ovlasti.
**Način provjere** | Dozvoljen rad isključivo zaposlenicima koji su uspješno prijavljeni unošenjem ispravnih podataka.
**Prioritet [1-5]** | 1
**Zahtjev** | Voditelj i zaposlenici rent-a-car servisa

**Identifikator** | **FZ-11**
-|-
**Zahtjev** | Prikaz kompletnog inventara automobila
**Obrazloženje** | Radi bolje informiranosti zaposlenika o automobilima koji su u ponudi moguće je provjeriti popis svih automobila neovisno o njihovoj dostupnosti.
**Način provjere** | Prikaz svih automobila koje je moguće rezervirati ili već jesu rezervirani.
**Prioritet [1-5]** | 4
**Zahtjev** | Voditelj i zaposlenici rent-a-car servisa

**Identifikator** | **FZ-12**
-|-
**Zahtjev** | Registracija novog korisnika
**Obrazloženje** | Mogućnost registracije novog korisnika u sustav gdje mu se dodjeljuje korisničko ime, lozinka i šifra pozicije na kojoj radi.
**Način provjere** | Dodavanje novog zaposlenika na listu zaposlenika i mogućnost prijave u sustav.
**Prioritet [1-5]** | 5
**Zahtjev** | Voditelj i zaposlenici rent-a-car servisa

### 3.1. Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
Svi navedeni zahtjevi s prioritetom manjim od 5 biti će realizirani u inicijalnoj verziji softvera. <br>
Redoslijed razvoja pojedinih zahtjeva je:
* FZ-10 - Autentifikacija korisnika
* FZ-3 - Unos cijene goriva
* FZ-4 - Evidencija podataka o rezervaciji
* FZ-5 - Naplata troškova iznajmljivanja
* FZ-6 - Pregled dostupnosti vozila
* FZ-8 - Unos podataka o vozilu
* FZ-1 - Prikaz godišnjeg financijskog izvještaja
* FZ-2 - Pregled ukupnog korištenja pojedinog vozila u promatranom vremenskom periodu
* FZ-7 - Isticanje vozila koje treba servisirati
* FZ-9 - Pregled podataka o vozilu
* FZ-11 - Prikaz kompletnog inventara vozila

Zahtjev kojiće se implementirati u narednoj verziji:
* FZ-12 - Registracija novog korisnika

## 4. Nefunkcionalni zahtjevi
### 4.1. Izgled softvera
NFZ-1 - Sustav je dizajniran u korporativnom stilu grafičkog sučelja. <br>
NFZ-2 - Sve funkcionalnosti se obavljaju preko grafičkog sučelja.

### 4.2. Upotrebljivost softvera
NFZ-3 - smanjuje se mogućnost grešaka prilikom rezervacije. <br>
NFZ-4 - intuitivno korištenje za zaposlenike upoznate s Excel tablicama.

### 4.3. Performanse softvera
NFZ-5 - sustav je dostupan 24 sata na dan, 365 dana u godini. <br>
NFZ-6 - mogućnost korištenja od strane više korisnika. <br>
NFZ-7 - skalabilnost bez potrebnih izmjena softvera.

### 4.4 Izvođenje softvera i okruženje
NFZ-8 - Sustav mora ispravno raditi na operacijskom sustavu windows 11.

### 4.5. Sigurnost i privatnost
NFZ-9 - Nije moguće pregledati podatke o kupcima bez registracije. <br>
NFZ-10 - Zaposlenicima niže razine nije dozvoljen pristup podacima o financijama.

### 4.6. Ostalo
Nema dodatnih zahtjeva.

## 5. Skice zaslona

### 5.1. Skica zaslona za prijavu u korisnički račun
[![opis slike](https://github.com/user-attachments/assets/821350c3-21f7-435a-af2f-3a0b55e75b0e)](https://github.com/user-attachments/assets/821350c3-21f7-435a-af2f-3a0b55e75b0e)

### 5.2. Skica zaslona za unos cijene goriva
[![opis slike](https://github.com/user-attachments/assets/c82ea5cd-8a49-4cac-a346-ca343066e8b2)](https://github.com/user-attachments/assets/c82ea5cd-8a49-4cac-a346-ca343066e8b2)

### 5.3. Skica zaslona za unos podataka o vozilu
[![opis slike](https://github.com/user-attachments/assets/832b3b3f-875d-4b60-b659-6375bf42cc75)](https://github.com/user-attachments/assets/832b3b3f-875d-4b60-b659-6375bf42cc75)

### 5.4. Skica zaslona za unos početnu stranicu
[![opis slike](https://github.com/user-attachments/assets/146f563b-f3ed-481b-9e5a-6770e78f8242)](https://github.com/user-attachments/assets/146f563b-f3ed-481b-9e5a-6770e78f8242)

### 5.5. Skica zaslona za pregled podataka o vozilu
[![opis slike](https://github.com/user-attachments/assets/5f2bf642-396e-46cb-85d6-744f41181fff)](https://github.com/user-attachments/assets/5f2bf642-396e-46cb-85d6-744f41181fff)

### 5.6. Skica zaslona za unos podataka o rezervaciji
[![opis slike](https://github.com/user-attachments/assets/e43fa531-0798-4058-9020-c545e9ede6b5)](https://github.com/user-attachments/assets/e43fa531-0798-4058-9020-c545e9ede6b5)

### 5.7. Skica zaslona za unos podataka prilikom zatvaranja rezervacije
[![opis slike](https://github.com/user-attachments/assets/4ac8e355-26ed-4f27-b96c-a85d34a95404)](https://github.com/user-attachments/assets/4ac8e355-26ed-4f27-b96c-a85d34a95404)

### 5.8. Skica zaslona za popis svih vozila
[![opis slike](https://github.com/user-attachments/assets/04f8e2d4-abf8-4657-8136-92d352c52d62)](https://github.com/user-attachments/assets/04f8e2d4-abf8-4657-8136-92d352c52d62)

### 5.9. Skica zaslona za upopis vozila koja nisu rezervirana niti na servisu
[![opis slike](https://github.com/user-attachments/assets/51404b48-bd2a-40ca-9902-9ad4d4bb51bc)](https://github.com/user-attachments/assets/51404b48-bd2a-40ca-9902-9ad4d4bb51bc)

### 5.10. Skica zaslona za popis aktivnih rezervacija
[![opis slike](https://github.com/user-attachments/assets/a0e8c5b1-58d5-4dc1-86b7-746cd4e4b9a9)](https://github.com/user-attachments/assets/a0e8c5b1-58d5-4dc1-86b7-746cd4e4b9a9)

### 5.11. Skica zaslona za pregled financija o vozilima
[![opis slike](https://github.com/user-attachments/assets/c7325dac-4a8a-4289-971c-61f018a19249)](https://github.com/user-attachments/assets/c7325dac-4a8a-4289-971c-61f018a19249)

### 5.12. Skica zaslona za pregled financijskih podataka o vozilu
[![opis slike](https://github.com/user-attachments/assets/762b5921-a392-4c64-9116-945b62ec8074)](https://github.com/user-attachments/assets/762b5921-a392-4c64-9116-945b62ec8074)

