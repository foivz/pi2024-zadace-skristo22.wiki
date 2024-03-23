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
* Nemogućnost praćenja prefenrecija i povratnih informacija studenata
* Neefikasno rukovanje narudžbama i jelovnicima
* Dugotrajno čekanje
* Nedostatak izvještaja o brzini pripreme

Novi sustav je zamišljen kao zamjena i poboljšanje starog uvodeći mnoge funkcionalnosti koje će otkloniti navedene probleme. Studenti će se prijavljivati u aplikaciju pomoću X-ice ili na temelju JMBAG-a i lozinke. Prava na prehranu studenata će se provjeravati u skladu s Informacijskim sustavom studentskih prava(ISSP). Pri svakom naručivanju će moći recenzirati jela na skali od 1 do 5. Ocjenjivat će se okus i poslužena količina uz što će studenti moći napisati komentar ako žele. Zbog sigurnosti u sustavu mora postojati točno jedna narudžba za točno jednog studenta koji je naručio određeno jelo kako bi mogao ostaviti recenziju. Ako je narudžba starija od 24 sata, student ju neće moći recenzirati. U slučaju da seustanovi da je neki jelovnik dobio ocjenu koja nije prihvatljiva, voditelj menze će biti obaviješten. Studenti će moći dobiti nagradu za recenziranje u obliku poklon bodova koji se mogu iskoristiti kao kuponi za plaćanje. Problem dugotrajnog čekanja će se riješiti uvođenjem _à la carte_ narudžbi koje se stavraju putem aplikacije umjesto naručivanja na blagajni. Uz to će biti moguće praćenje statusa narudžbe, a mogući statusi su:

|Status |
|-------------- | 
|Narudžba zadana|
|U obradi|
|Jelo pripremljeno|
|Posluženo|

Uvid u brzinu pripreme i najpopularnija jela je vrlo važno zbog povećanja kvalitete usluge i raznovrsnosti ponude. Ponude će definirati zaposlenici, a za svaki dan u tjednu će se kreirati tri menija koji moraju sadržavati sljedeće:

|Stavke menija |
|--------------|
|Juha|
|Glavno jelo|
|Prilog|
|Desert|

### 1.3. Definicije, akronimi i skraćenice

* **SCVZ** - Studentski centar Varaždin
* **à la carte** - sustav restoranskog poslovanja koji se temelji na narudžbi jela iz jelovnika
* **X-ica** - neformalni naziv za studentsku iskaznicu
* **ISSP** - Informacijski sustav studentskih prava

### 1.4. Reference

### 1.5. Struktura dokumenta

U 2. poglavlju <br/><br/>
U 3. poglavlju <br/><br/>
U 4. poglavlju <br/><br/>
U 5. poglavlju <br/><br/>

## 2. OPĆENITI OPIS

### 2.1. Perspektiva proizvoda

Novo softversko rješenje za podršku u radu SCVZ-a nije samostalno i neovisno, već je dio informacijskog sustava koji obuhvaća mnogo različitih aspekata poslovanja i usluga koje su dostupne studentima. Također, rješenje surađuje s drugim sustavima unutar SCVZ-a, kao i s vanjskim susatvima. <br/>
U kontekstu odnosa s drugim sustavima, rješenje radi  uz pomoć ISSP-a i vanjskih sustava za upravljanje financijama. Provjera valjanosti studentskih prava se vrši prema ISSP-u, a kartično plaćanje i praćenje transakcija je omogućeno vanjskim sustavima za upravljanje financijama. Budući da se studentima dodjeljuju poklon bodovi koji se mogu pretvoriti u kupone, integracija sa sustavima za upravljanje financijama omogućava praćenje, izdavanje i korištenje kupona kao načina plaćanja. Novo rješenje bi mogao koristiti bazu podataka kako za pohranu podataka o narudžbama, studentima i recenzijama. Uz to, operacijski sustav koji bi mogao podržati rješenje bi mogao biti Windows. Kako bi podržalo _à la carte_ naručivanje, rješenje mora koristiti tehnologije poput Bluetooth ili NFC uređaja za komunikaciju s POS (Point of Sale) sustavom u restoranu. Takva komunkacija omogućava prenošenje narudžbi iz aplikacije u sustav na daljnu obradu.

### 2.2. Funkcije proizvoda

Korisnici novog sustava za praćenje narudžbi od softvera očekuju:

* Brži i jednostavniji proces naručivanja
* Mogućnost praćenja statusa narudžbe
* Slanje povratnih informacija o obrocima
* Nagrade za recenziranje
* Praćenje najpopularnijih jela
* Izvještavanje o brzini pripreme

### 2.3. Karakteristike korisnika

Osnovni korisnici sustava su studenti koji svakodnevno naručuju hranu u menzi. Oni će se redovno prijavljivati u sustav, naručivati i recenzirati hranu, pregledavati jelovnike i pratiti narudžbe. S obzirom da su studenti većinom mlade osobe, vrlo su vješti u korištenju tehnologije. Zaposlenici menze, uključujući blagajnike i voditelja, će sustav koristiti u poslovne svrhe. Dakle, evidencija narudžbi, administracija sustava, generiranje izvještaja i nadzor statusa narudžbi su ključne aktivnosti koje će raditi zaposlenici. Oni će možda trebati podršku pri korištenju sustava i tehnologija jer su te aktivnosti kompeksnije od onih koje studenti rade.
 
### 2.4. Ograničenja

Sustav bi sadržavao privatne podatke studenata (informacije s X-ice ili JMBAG) koji su zaštićeni GDPR-om, stoga treba ograničiti pristup tako da samo studenti i zaposlenici bi imali pristup takvim podacima. Pristup aplikaciji će imati samo studenti koji ispunjavaju uvjete, točnije kojima je potvrđena valjanost studentskih prava. Recenziranje jela će biti moguće unutar 24 sata od naručivanja, nakon toga student neće biti u mogućosti dati povratnu informaciju. Zlouporaba sustava će se spriječiti tako da narudžbu student može recenzirati samo jednom uz uvjet da je u sustavu ta narudžba povezana s tim studentom. S obzirom da studenti s dobivenim bodovima mogu plaćati narudžbe, nakon plaćanja studentu će se smanjiti saldo kupona. Nadalje, u aplikaciji će se moći naručiti isključivo čitav meni, a ne pojedine stavke menija. Svaki meni mora sadržavati po jednu stavku iz svake kategorije koja je navedena u opsegu zahtjeva.

### 2.5. Pretpostavke i ovisnosti

Tijekom izrade sustava se ne očekuje unaprijeđenje tehnologija koje će se koristiti. Jedine izmjene koje će se događati su izmjene ponude hrane jer se meni mijenja svaki dan te uvođenjem novih ponuda i uklanjanjem onih koje nisu dostigle očekivane recenzije neće utjecati na samu strukturu sustava. Ne očekivaju se veće promjene koje će dovesti do problema u radu sustava.

### 2.6. Ostalo

Nije uočena potreba za objašnjenjem drugih aspekata.

## 3. FUNKCIONALNI ZAHTJEVI

| Identifikator   | FZ-1 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti prijavu samo korisnicima koji ispunjavaju uvjete. |
| Obrazloženje    | Sustav će koristiti samo studenti kojima su potvrđena studentska prava u ISSP-u. <br/> Ostali građani neće moći pristupiti aplikaciji, tako će se spriječiti zlouporaba. |
| Način provjere  | Prilikom prijave će se unositi JMBAG ili podaci s X-ice. Ako podaci odgovaraju studentu koji ima pravo na prehranu u menzi, prijava će biti uspješna. Ako podaci ne odgovaraju studentu koji ima pravo na prehranu u menzi, prijava neće biti uspješna što rezultira vraćanjem na registracijsku stranicu. |
| Prioritet [1-5] |  1  |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-2 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti naručivanje hrane. |
| Obrazloženje    | Studenti će u aplikaciji moći pregledavati menije za određeni dan. Nakon odabira menija narudžba se evidentira. |
| Način provjere  | Kada student naruči meni, zaposlenik menze provjerava je li narudžba zaprimljena. Također, bit će moguće naručiti samo čitav meni umjesto pojedinih stavki. |
| Prioritet [1-5] | 1 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-3 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti praćenje statusa narudžbe. |
| Obrazloženje    | Studenti će svoju narudžbu moći pratiti kroz faze pripreme. Točno će se znati je li narudžba zadana, u obradi, pripremljena ili poslužena. |
| Način provjere  | Prilikom izmjene statusa narudžbe bit će zabilježeno vrijeme svake izmjene koje će biti vidljive studentima. Tako će se vidjeti koliko treba za svaku aktivnost u posluživanju narudžbe. |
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

<br/>

| Identifikator   | FZ-5 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti brisanje obroka koji nemaju zadovoljavajuću ocjenu. |
| Obrazloženje    | Voditelj menze će moći kontrolirati ponude hrane. Ako neki obrok ima ocjenu nižu od ocjene određene od strane SCVZ-a, obrok se briše iz ponude. |
| Način provjere  | Sustav provjerava je li dobivena ocjena manja od ocjene određene od strane SCVZ-a. Ukoliko je ocjena manja, sustav SCVZ-u predlaže brisanje obroka iz ponude. Prije nego što se obrok trajno obriše, sustav će zatražiti potvrdu o brisanju što će spriječiti slučajna brisanja. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-6 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti dodjelu poklon bodova. |
| Obrazloženje    | Nakon svake recenzije studentima će biti dodijeljeni poklon bodovi. Bodove će moći pretvoriti u kupone koji će se koristiti za plaćanje narudžbi. Prilikom svakog plaćanja narudžbe kuponima studentu će se smanjiti raspoloživi saldo. |
| Način provjere  | Sustav će automatski unijeti dobivene bodove ako je student napisao recenziju. Ako student želi platiti narudžbu kuponima, sustav će provjeriti ima li student dovoljno bodova za plaćanje. Ukoliko nema, sustav će obavijestiti studenta. Ukoliko ima, narudžba će biti plaćena. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-7 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti prikaz raspoloživih poklon bodova. |
| Obrazloženje    |  |
| Način provjere  |  |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-8 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti ispis izvještaja o najpopularnijim obrocima za određen period. |
| Obrazloženje    |  |
| Način provjere  |  |
| Prioritet [1-5] | 3 |
| Izvor/Porijeklo | SCVZ |

<br/>

| Identifikator   | FZ-9 |
|-----------------|------|
| Zahtjev         | Sustav će omogućiti prikaz brzine pripreme jela. |
| Obrazloženje    |  |
| Način provjere  |  |
| Prioritet [1-5] | 4 |
| Izvor/Porijeklo | SCVZ |


### 3.1. Dinamika realizacije zahtjeva (engl. Apportioning of requirements)

## 4. NEFUNKCIONALNI ZAHTJEVI