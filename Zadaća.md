# Specifikacija softverskih zahtjeva za <br/> _Sustav za praćenje narudžbi u studentskom restoranu_

<p align="right">
<b>Kolegij</b>: Programsko inženjerstvo <br/>
<b>Akademska godina</b>: 2023./2024. <br/>
<b>Autor</b>: Sara Krišto <br/>
<b>Datum</b>: Ožujak, 2024.
</p>

## 1. UVOD
### 1.1. Svrha

Svrha specifikacije zahtjeva je predstavljanje novog softvera za praćenje narudžbi u studentskom restoranu. Naime, Studentski centar Varaždin (SCVZ) želi uvesti novi sustav kako bi se studentima osiguralo najbolje moguće iskustvo kao i efikasniji rad zaposlenika. U nastavku dokumenta potrebno je jasno definirati sve funkcionalne i nefunkcionalne zahtjeve kako bi se osiguralo da razvojni tim razumije kakvu aplikaciju treba izgraditi i kako bi bilo jasno kako će sustav funkcionirati. <br/> <br/>
Specifikacija zahtjeva je pravljena po korisničkim zahtjevima SCVZ-a, a namijenjena je različitim osobama koje sudjeluju u razvoju i implementaciji softvera. Dakle, ovaj dokument je predviđen za softverske inženjere, programere, dizajnere kao i menadžment SCVZ-a. Razvojni tim će izraditi aplikaciju na osnovu ovog dokumenta pa zahtjevi i specifikacije koji moraju biti implementirani u aplikaciju trebaju biti jasno definirani. Menadžment SCVZ-a, koji je odgovoran za vođenje i upravljanje restoranom, mora razumjeti dokument kako bi mogli pružiti podršku i smjernice za implementaciju. <br/>
Naručitelj (SCVZ) mora biti siguran da su zahtjevi u dokumentu u skladu s njegovim stvarnim željama i zahtjevima. Specifikacija zahtjeva može poslužiti kao osnova za pregovaranje između SCVZ-a i razvojnog tima o detaljima projekta, uključujući troškove, rokove i obim rada. Stoga je važno da SCVZ detaljno prouči i odobri dokument prije nego što započne proces implementacije novog softvera.

### 1.2. Opseg

Problemska domena kojom se bavi softversko rješenje je sustav za praćenje narudžbi. Rješenje će omogućiti studentima jednostavno naručivanje hrane putem aplikacije, dok će osoblju restorana pružiti alate za učinkovito upravljanje narudžbama. Najveći problemi trenutnog sustava su:
* Nemogućnost praćenja preferencija i povratnih informacija studenata
* Neefikasno rukovanje narudžbama i jelovnicima
* Dugotrajno čekanje
* Nedostatak izvještaja o brzini pripreme

Novi sustav, nazvan "BrainBite", je zamišljen kao novo rješenje koje uvodi mnoge funkcionalnosti koje će otkloniti navedene probleme. Studenti će se prijavljivati u aplikaciju pomoću X-ice ili na temelju JMBAG-a i unaprijed zadane lozinke, a zaposlenici pomoću korisničkog imena i lozinke. Prava na subvenciju u menzi studenata će se provjeravati u skladu s Informacijskim sustavom studentskih prava (ISSP). Pri svakom naručivanju studenti će moći recenzirati jela na skali od 1 do 5. Ocjenjivat će se okus i poslužena količina uz što će studenti moći napisati komentar ako žele. Zbog sigurnosti u sustavu mora postojati točno jedna narudžba za točno jednog studenta koji je naručio određeno jelo kako bi mogao ostaviti recenziju. Ako je narudžba starija od 24 sata, student ju neće moći recenzirati. U slučaju da se ustanovi da je neki jelovnik dobio ocjenu koja nije prihvatljiva, voditelj menze će biti obaviješten. Studenti će moći dobiti nagradu za recenziranje u obliku poklon bodova koji se mogu iskoristiti kao kuponi za plaćanje. Problem dugotrajnog čekanja će se riješiti uvođenjem _à la carte_ narudžbi koje se stavraju putem aplikacije umjesto naručivanja na blagajni. Uz to će biti moguće praćenje statusa narudžbe, a mogući statusi su:

|Status |
|-------------- | 
|Narudžba zadana|
|U obradi|
|Jelo pripremljeno|
|Posluženo|

Uvid u brzinu pripreme i najpopularnija jela je vrlo važno zbog povećanja kvalitete usluge i raznovrsnosti ponude. Katalog jela će definirati zaposlenici, a za svaki dan u tjednu će se kreirati tri menija koji moraju sadržavati sljedeće:

|Stavke menija |
|--------------|
|Juha|
|Glavno jelo|
|Prilog|
|Desert|

### 1.3. Definicije, akronimi i skraćenice

* **SCVZ** - Studentski centar Varaždin
* **à la carte** - jelovnik sa ukupnom gastronomskom ponudom i naznačenim cijenama
* **X-ica** - neformalni naziv za studentsku iskaznicu
* **ISSP** - Informacijski sustav studentskih prava

### 1.4. Reference

- “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841 <br/>
- Korisnički zahtjev za Sustav za praćenje narudžbi u studentskom restoranu - https://elf.foi.hr/pluginfile.php/201855/mod_resource/content/11/Zadatak%20-%20SCVZ.pdf

### 1.5. Struktura dokumenta

U 2. poglavlju detaljnije opisujemo novi sustav te njegovu interakciju i povezanost s drugim informacijskim sustavima. Navode se tehnologije koje će sustav koristiti kao i tko će ga koristiti. Uz to postoje brojna ograničenja kojih se moramo pridržavati pri izradi sustava. U nastavku dokumenta navode se i glavne funkcionalnosti koje korisnik očekuje od novog sustava. <br/>
U 3. poglavlju će biti navedeni funkcionalni zahtjevi koji će pomoći razvojnom timu pri izgradnji sustava. Zahtjevi će biti detaljno opisani s obrazloženjem, načinima provjere i razinom prioriteta. <br/>
U 4. poglavlju će biti navedeni svi nefunkcionalni zahjtevi vezani uz izgled, performanse, upotrebljivost i sigurnost sustava. <br/> U 5. poglavlju će biti prikazane skice zaslona različitih funkcionalnih zahtjeva. Skice će poslužiti kao vizualizacija aplikacije, a ne kao prototip ili završni dizajn.

## 2. OPĆENITI OPIS

### 2.1. Perspektiva proizvoda

Novo softversko rješenje za podršku u radu SCVZ-a nije samostalno i neovisno, već je dio informacijskog sustava koji obuhvaća mnogo različitih aspekata poslovanja i usluga koje su dostupne studentima. Također, rješenje surađuje s drugim sustavima unutar SCVZ-a, kao i s vanjskim sustavima. <br/>
U kontekstu odnosa s drugim sustavima, rješenje radi  uz pomoć ISSP-a i vanjskih sustava za upravljanje financijama. Provjera valjanosti studentskih prava se vrši prema ISSP-u, a kartično plaćanje i praćenje transakcija je omogućeno vanjskim sustavima za upravljanje financijama. Budući da se studentima dodjeljuju poklon bodovi koji se mogu pretvoriti u kupone, integracija sa sustavima za upravljanje financijama omogućava praćenje, izdavanje i korištenje kupona kao načina plaćanja. Novo rješenje bi mogao koristiti bazu podataka za pohranu podataka o narudžbama, studentima i recenzijama. Uz to, operacijski sustav koji bi mogao podržati rješenje bi mogao biti Windows. Kako bi podržalo _à la carte_ naručivanje, rješenje mora koristiti tehnologije poput Bluetooth ili NFC uređaja za komunikaciju s POS (Point of Sale) sustavom u restoranu. Takva komunkacija omogućava prenošenje narudžbi iz aplikacije u sustav na daljnu obradu.

### 2.2. Funkcije proizvoda

Korisnici "BrainBite" sustava za praćenje narudžbi od softvera očekuju:

* Prijavu u sustav
* Mogućnost praćenja statusa narudžbe
* Slanje povratnih informacija o obrocima
* Nagrade za recenziranje u obliku kupona za plaćanje
* Praćenje najpopularnijih jela
* Izvještavanje o brzini pripreme
* Mogućnost definiranja kataloga i menija

### 2.3. Karakteristike korisnika

Osnovni korisnici sustava su studenti koji svakodnevno naručuju hranu u menzi. Oni će se redovno prijavljivati u sustav, naručivati i recenzirati hranu, pregledavati jelovnike i pratiti narudžbe. S obzirom da su studenti većinom mlade osobe, vrlo su vješti u korištenju tehnologije. Zaposlenici menze, uključujući blagajnike i voditelja, će sustav koristiti u poslovne svrhe. Dakle, evidencija narudžbi, administracija sustava, generiranje izvještaja i nadzor statusa narudžbi su ključne aktivnosti koje će raditi zaposlenici. Oni će možda trebati podršku pri korištenju sustava i tehnologija jer su te aktivnosti kompeksnije od onih koje studenti rade.
 
### 2.4. Ograničenja

* "BrainBite" bi sadržavao privatne podatke studenata (podaci s X-ice ili JMBAG i lozinka) koji su zaštićeni GDPR-om, stoga treba ograničiti pristup tako da samo studenti i zaposlenici bi imali pristup takvim podacima. Pristup aplikaciji će imati samo studenti koji ispunjavaju uvjete, točnije kojima je potvrđena valjanost studentskih prava.
* Za pravilno funkcioniranje sustava treba osigurati pravilnu povezanost s ostalim sustavima i tehnologijama koje će "BrainBite" koristiti. Takav hardver ne smije biti zastarjel kako bi se omogućila povezanost i pouzdanost sustava.

### 2.5. Pretpostavke i ovisnosti

Tijekom izrade sustava se ne očekuje unaprijeđenje tehnologija koje će se koristiti te se ne očekuju veće promjene koje će dovesti do problema u radu sustava.

### 2.6. Ostalo

Nije uočena potreba za objašnjenjem drugih aspekata.

## 3. FUNKCIONALNI ZAHTJEVI

| Identifikator   | FZ-1 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti prijavu samo korisnicima koji ispunjavaju uvjete. |
| Obrazloženje    | Sustav će koristiti samo studenti kojima su potvrđena prava subvencije u menzi u ISSP-u. <br/> Ostali građani neće moći pristupiti aplikaciji, tako će se spriječiti zlouporaba. |
| Način provjere  | Prilikom prijave će se unositi JMBAG ili podaci s X-ice. Ako podaci odgovaraju studentu koji ima pravo na subvenciju u menzi, prijava će biti uspješna. Ako podaci ne odgovaraju studentu koji ima pravo na subvenciju u menzi, prijava neće biti uspješna što rezultira vraćanjem na registracijsku stranicu. |
| Prioritet [1-5] |  1  |
| Izvor/Porijeklo | SCVZ |

<img src="https://github.com/foivz/pi2024-zadace-skristo22/assets/162181861/b9b85dab-dd73-4cea-870f-bd28134e92d0" width="700" height="450">

| Identifikator   | FZ-2 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti naručivanje hrane. |
| Obrazloženje    | Studenti će u aplikaciji moći pregledavati ponudu za određeni dan. Nakon odabira obroka, sustav će evidentirati narudžbu koja će ići u proces pripreme. |
| Način provjere  | Ako nakon pregledavanja ponude student naruči obrok i potvrdi narudžbu, sustav će evidentirati narudžbu te poslati ispisati povratnu informaciju da je narudžba zaprimljena. Ako narudžba nije potvrđena od strane studenta, narudžba se neće poslati u daljnju obradu. |
| Prioritet [1-5] | 1 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-3 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti praćenje statusa narudžbe. |
| Obrazloženje    | Studenti će svoju narudžbu moći pratiti kroz faze pripreme. Točno će se znati je li narudžba zadana, u obradi, pripremljena ili poslužena. |
| Način provjere  | Prilikom izmjene statusa narudžbe bit će zabilježeno vrijeme svake izmjene. Vrijeme izmjene i status će biti vidljivo studentima. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-4 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti recenziranje obroka. |
| Obrazloženje    | Nakon naručivanja otvorit će se mogućnost recenziranja koja će ostati otvorena 24 sata. Recenzirat će se okus i količina na skali od 1 do 5. Ako student želi, može napisati dodatni komentar uz recenziju. |
| Način provjere  | Jednu narudžbu može recenzirati samo jedan student koji je stvorio navedenu narudžbu. Nadalje, mora postojati narudžba povezana sa studentom i obrokom koje je naručio. Nakon 24 sata od naručivanja zaključat će se mogućnost recenziranja. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | SCVZ |

<img src="https://github.com/foivz/pi2024-zadace-skristo22/assets/162181861/c39b2391-28de-4ca4-8ae9-30fe64b436fd" width="500" height="650">

| Identifikator   | FZ-5 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti brisanje obroka koji nemaju zadovoljavajuću ocjenu. |
| Obrazloženje    | SCVZ će moći kontrolirati ponude hrane. Ako neki obrok ima ocjenu nižu od ocjene određene od strane SCVZ-a, obrok se briše iz ponude. |
| Način provjere  | "BrainBite" provjerava je li dobivena ocjena manja od ocjene određene od strane SCVZ-a. Ukoliko je ocjena manja, sustav SCVZ-u predlaže brisanje obroka iz ponude. Prije nego što se obrok trajno obriše, sustav će zatražiti potvrdu o brisanju što će spriječiti slučajna brisanja. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-6 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti dodjelu poklon bodova. |
| Obrazloženje    | Nakon svake recenzije studentima će biti dodijeljeni poklon bodovi. Bodove će moći pretvoriti u kupone koji će se koristiti za plaćanje narudžbi. |
| Način provjere  | Sustav će automatski unijeti dobivene bodove ako je student napisao recenziju. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-7 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti plaćanje narudžbe kuponima. |
| Obrazloženje    | "BrainBite" će studentima nuditi opciju plaćanja narudžbe dodijeljenim kuponima. |
| Način provjere  | Ako student želi platiti narudžbu kuponima, sustav će provjeriti ima li student dovoljno bodova za plaćanje. Ukoliko nema, sustav će obavijestiti studenta. Ukoliko ima, narudžba će biti plaćena. Prilikom svakog plaćanja narudžbe kuponima studentu će se smanjiti raspoloživi saldo. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-8 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti prikaz raspoloživih poklon bodova. |
| Obrazloženje    | Sustav će pratiti bodove koje student dobije nakon recenziranja obroka. Studentu će se prikazati koliko bodova ima. Također će biti vidljiv raspoloživi saldo kupona. |
| Način provjere  | Nakon što student plati obrok kuponom, sustav će oduzeti naplaćenu vrijednost obroka od ukupnog salda. Potom će sustav ažurirati broj bodova. Prikazat će se novo stanje ukupnih bodova. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | SCVZ |

<img src="https://github.com/foivz/pi2024-zadace-skristo22/assets/162181861/23e94af2-bf4d-4489-b68e-2a6cb0dcdbb9" width="500" height="650">

| Identifikator   | FZ-9 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti uvid u najpopularnije obroke za određeni period. |
| Obrazloženje    | Zaposlenici će moći pratiti najpopularnije obroke za određeni dan, tjedan ili mjesec. Sustav će ispisati listu obroka koji su najviše puta naručeni. |
| Način provjere  | Sustav će računati koliko puta su sva dostupna jela naručena. Zatim će prikazati obroke koji su najpopularniji među studentima. |
| Prioritet [1-5] | 3 |
| Izvor/Porijeklo | SCVZ |

<img src="https://github.com/foivz/pi2024-zadace-skristo22/assets/162181861/6f9369a7-0a31-410e-8801-ae966214fbe5" width="700" height="450">

| Identifikator   | FZ-10 |
|-----------------|-------|
| Zahtjev         | Sustav će omogućiti prikaz izvještaja o brzini pripreme jela. |
| Obrazloženje    | Na zahtjev zaposlenika, "BrainBite" će prikazati izvještaj o brzini pripreme jela. Izvještaj će pružiti uvid zaposlenicima u efikasnost posluživanja narudžbi. |
| Način provjere  | Sustav će analizirati koliko se dugo narudžbe prosječno nalaze u statusu "u obradi". Zatim će prikazati izvještaj s podacima o brzini pripreme. |
| Prioritet [1-5] | 4 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-11 |
|-----------------|-------|
| Zahtjev         | Sustav će omogućiti evidentiranje uobičajenih narudžbi. |
| Obrazloženje    | Zaposlenici će moći evidentirati ako određeni student često naručuje isti obrok na blagajni. Bit će moguće naručiti samo čitav meni umjesto pojedinih stavki. |
| Način provjere  | Zaposlenik će morati zabilježiti na kojeg studenta se narudžba odnosi pomoću identifikacijskog broja X-ice. Sustav će provjeriti je li naručen čitav meni. Ako je naručen meni, narudžba će se evidentirati za navedenog studenta. |
| Prioritet [1-5] | 4 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-12 |
|-----------------|-------|
| Zahtjev         | Sustav će omogućiti definiranje kataloga. |
| Obrazloženje    | Zaposlenici će imati mogućnost definiranja kataloga svih dostupnih obroka dodavanjem novih obroka. Također će se moći brisati obroci iz kataloga. |
| Način provjere  | Nakon svake izmjene kataloga sustav će ažurirati ponudu. Prije brisanja obroka, sustav će od korisnika tražiti potvrdu za brisanje. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-13 |
|-----------------|-------|
| Zahtjev         | Sustav će omogućiti definiranje menija za svaki dan u tjednu. |
| Obrazloženje    | Za svaki dan u tjednu, zaposlenici će definirati tri menija koji će sadržavati po jednu stavku iz kategorija: juha, glavno jelo, prilog, desert. |
| Način provjere  | Ukoliko zaposlenik ne unese jednu od stavki, sustav će ga upozoriti. Meni će se moći definirati tek nakon što zaposlenik unese sve potrebne stavke. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | SCVZ |

<br/>

### 3.1. Dinamika realizacije zahtjeva (engl. Apportioning of requirements)

U inicijalnoj verziji softverskog rješenja će biti realizirani zahtjevi s prioritetima 1 i 2, a to su:

* **FZ-1** - Sustav će omogućiti prijavu samo korisnicima koji ispunjavaju uvjete.
* **FZ-2** - Sustav će omogućiti naručivanje hrane.
* **FZ-3** - Sustav će omogućiti praćenje statusa narudžbe.
* **FZ-4** - Sustav će omogućiti recenziranje obroka.
* **FZ-5** - Sustav će omogućiti brisanje obroka koji nemaju zadovoljavajuću ocjenu.
* **FZ-6** - Sustav će omogućiti dodjelu poklon bodova.
* **FZ-7** - Sustav će omogućiti plaćanje narudžbe kuponima.
* **FZ-8** - Sustav će omogućiti prikaz raspoloživih poklon bodova.
* **FZ-12** - Sustav će omogućiti definiranje kataloga.
* **FZ-13** - Sustav će omogućiti definiranje menija za svaki dan u tjednu.

U narednim verzijama će se realizirati ostali zahtjevi s prioritetima 3 i 5, a to su:

* **FZ-9** - Sustav će omogućiti uvid u najpopularnije obroke za određeni period.
* **FZ-10** - Sustav će omogućiti izvještaj o brzini pripreme jela.
* **FZ-11** - Sustav će omogućiti evidentiranje uobičajenih narudžbi.

## 4. NEFUNKCIONALNI ZAHTJEVI

### 4.1. Izgled softvera

* **NFZ-1** - Sustav će uspostaviti interakciju s korisnikom uz pomoć grafičkog sučelja.
* **NFZ-2** - Sustav će biti napravljen u modernom stilu s jasnim i jednostavnim ikonama.

### 4.2. Upotrebljivost softvera

* **NFZ-3** - Sustav će imati sučelje koje je intuitivno za korištenje
* **NFZ-4** - Sustav će korisnicima nuditi opciju omogućavanja visokog kontrasta teksta koje će pomoći osobama sa slabijim vidom ili disleksijom

### 4.3. Performanse softvera

* **NFZ-5** - Sustav će biti dostupan korisnicima isključivo tijekom radnog vremena studentskog restorana
* **NFZ-6** - Sustav će biti precizan na dvije decimale kada je u pitanju računanje cijene ili statističkih podataka.

### 4.4. Izvođenje softvera i okruženje

* **NFZ-7** - Sustav će biti namijenjen za korištenje na računalima koji imaju instaliran Windows 10 ili noviju veriju Windows operacijskog sustava

### 4.5. Sigurnost i privatnost

* **NFZ-8** - Sustav će ograničiti korištenje softvera tako da samo studenti s pravom na subvenciju u menzi i zaposlenici menze mogu pristupiti softveru

### 4.6. Ostalo

Nije uočena potreba za navođenjem dodatnih nefunkcionalnih zahtjeva.

## 5. SKICE ZASLONA

### 5.1. Skica zaslona za prijavu

<img src="https://github.com/foivz/pi2024-zadace-skristo22/assets/162181861/b9b85dab-dd73-4cea-870f-bd28134e92d0" width="700" height="450">

### 5.2. Skica zaslona za recenziranje obroka

<img src="https://github.com/foivz/pi2024-zadace-skristo22/assets/162181861/c39b2391-28de-4ca4-8ae9-30fe64b436fd" width="500" height="650">

### 5.3. Skica stanja bodova

<img src="https://github.com/foivz/pi2024-zadace-skristo22/assets/162181861/23e94af2-bf4d-4489-b68e-2a6cb0dcdbb9" width="500" height="650">

### 5.4. Skica najpopularnijih obroka 

<img src="https://github.com/foivz/pi2024-zadace-skristo22/assets/162181861/6f9369a7-0a31-410e-8801-ae966214fbe5" width="700" height="450">