# Specifikacija softverskih zahtjeva za _Sustav za praćenje narudžbi u studentskom restoranu_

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

Novi sustav je zamišljen kao zamjena i poboljšanje starog uvodeći mnoge funkcionalnosti koje će otkloniti navedene probleme. Studenti će se prijavljivati u aplikaciju pomoću X-ice ili na temelju JMBAG-a i lozinke. Prava na prehranu studenata će se provjeravati u skladu s Informacijskim sustavom studentskih prava. Pri svakom naručivanju će moći recenzirati jela na skali od 1 do 5. Ocjenjivat će se okus i poslužena količina uz što će studenti moći napisati komentar ako žele. Zbog sigurnosti u sustavu mora postojati točno jedna narudžba za točno jednog studenta koji je naručio određeno jelo kako bi mogao ostaviti recenziju. Ako je narudžba starija od 24 sata, student ju neće moći recenzirati. U slučaju da seustanovi da je neki jelovnik dobio ocjenu koja nije prihvatljiva, voditelj menze će biti obaviješten. Studenti će moći dobiti nagradu za recenziranje u obliku poklon bodova koji se mogu iskoristiti kao kuponi za plaćanje. Problem dugotrajnog čekanja će se riješiti uvođenjem _à la carte_ narudžbi koje se stavraju putem aplikacije umjesto naručivanja na blagajni. Uz to će biti moguće praćenje statusa narudžbe, a mogući statusi su:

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

### 1.4. Reference

### 1.5. Struktura dokumenta

U 2. poglavlju <br/><br/>
U 3. poglavlju <br/><br/>
U 4. poglavlju <br/><br/>
U 5. poglavlju <br/><br/>

## 2. OPĆENITI OPIS

### 2.1. Perspektiva proizvoda


