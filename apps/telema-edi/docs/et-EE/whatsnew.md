---
---

##### Versioon 25.0.26320.0 | 2026-12-04
- PDF-manus leitakse sissetulevast e-dokumendist nüüd kindlamalt. Kui failinimi puudub, kasutatakse nime attachment.pdf.
- Mitmed väiksemad parendused.

##### Versioon 25.0.26320.0 | 2026-11-17
- E-dokumendi tabelid ei olnud nähtavad "Säilitamise poliitika" funktsionaalsuses. See probleem on parandatud.

##### Versioon 25.0.26295.0 | 2026-10-22
- Partnerite e-dokumendi (hankijate loend) väljastamist on täiendatud. Varasemalt oli kasutus mõeldud mFlow kontekstis, kuid sobib nüüd ka eFlow jaoks kasutamiseks.
- 4-dok skeemi tarnekinnituse erinevuste käsitlemist on lihtsustatud. Selle jaoks on lisatud müügitellimuse ridadele "EDI" nimeline tegevustegrupp.
- "Ära saada e-dokumendina" on lisatud (vaikimisi peidus) ka müügitagastuskorraldusele.

##### Versioon 25.0.26164.0 | 2026-06-12
- Telema eFlow ostuarvele makseinfo väljastamine on muudetud seadistatavaks läbi EDI seadistuse lehe.

##### Versioon 25.0.26145.0 | 2026-05-25
- Telema eFlow ostuarvele makseinfo väljastamist on muudetud töökindlamaks. Muuhulgas ei ole makseinfo saatmiseks enam hankja kaardil vaja märkida "Väljasta e-makse".

##### Versioon 25.0.26135.0 | 2026-05-15
- Lisandus dimensioonide eksport eFlow jaoks.
- Täiendatud ostuarve real hinna/summa ümardamist, et vältida võimalikku tõrget "...kehtetu allahindlus".

##### Versioon 25.0.26120.0 | 2026-04-30
- Litsentsikontrolli jaoks vajalik laienduse säte "Luba HttpClient päringuid" lülitatakse laienduse kasutamisel automaatselt sisse.

##### Versioon 25.0.26119.0 | 2026-04-29
- BC28 ühilduvus.
- Lisandus remadv e-dokumendi väljastamine. Tegu on eFlow ostuarve lõplikul sulgemisel makseinfo väljastamisega. Kui hankija kaardil on märgitud "Väljasta e-makse", siis makse konteerimisel koostatakse vastav e-dokument.
- Müügidokumentidele on lisatud (vaikimisi peidus) arvutatav väli "Märkus". Näitab infot (esimest rida) dokumendi märkuste lehelt (alamtabel Müügi märkuse rida). Nii saab märkuse tuua kasutajale kohe märgatavaks.

##### Versioon 25.0.26099.0 | 2026-04-16
- Ostutellimuse e-dokumenti lisatakse kommentaarid (Purch. Comment Line).
- Ostutellimuse e-dokumendi reale lisatakse VATCode.

##### Versioon 25.0.26050.0 | 2026-02-19
- Vastavalt Telema soovitusele on ostutellimuselt eemaldatud ReceiverRegNum ja ReceiverCountryCode ning lisatud ItemPrice.
- Seerianr võetakse ostutarnelt ja ostuarvelt edaspidi ainult juhul, kui kauba jälgimistähise seadistuses on seerianumbri kasutamine ostu puhul aktiveeritud.
- MatchFlow puhul ei pea enam hankija kaardil märkima e-tellimuse ja e-tarne väljastamist. Need on vajalik märkida ainult juhul, kui dokumente soovitakse tarnijale saata.

##### Versioon 25.0.26023.0 | 2026-01-23
- Lisandus PR kontode tuvastamine e-dokumendi salvestamisel ostutellimuseks (ostuarve puhul oli juba varasemalt toetatud).
- Veebikaustadele lisandus Azure File Share ja Azure Blob Storage tugi.
- Ettevõtte või andmebaasi (toodangu keskkond) kopeerimisel tühjendatakse ühendusinfo, et vältida tahtmatut andmevahetuse käivitamist koopias.

##### Versioon 22.5.25343.0 | 2025-12-09
- Lisandus Telema mFlow funktsionaalsus, mis hõlbustab ostuarve kontrollimist ja vastendamist tellimuse ning tarnega.

##### Versioon 22.5.25251.0
- Tõrkes e-dokumente sai varem tühistada ükshaaval. Lisandus võimalus märgitud e-dokumendid korraga tühistada.
- Müügitellimuse lähetatud kogused, mis ei saanud tarnekinnitust ja jäid arveldamata 4dok skeemis, saab nüüd lihtsasti parandada tegevusega "Correct Shipped & Not Invoiced Items", mis konteerib jäägid fiktiivseks arveks ja kohe ka krediteerib selle.

##### Versioon 21.5.25127.0
- Lisandus arvete saatmisvõimalus Läti e-aadressi võrku. Selleks tuleb täita "LV e-aadress" kliendi kaardil ja EDI seadistuses (ettevõtte enda oma).

##### Versioon 21.5.25048.0
- Lisandus arvete saatmisvõimalus PEPPOL võrku. Selleks tuleb täita "Peppol ID" kliendi kaardil ja EDI seadistuses (ettevõtte enda oma). Mõõtühikute lehel tuleb täita "Rahvusvaheline standardkood".

##### Versioon 21.5.24180.0
- Lisandus Docura operaatorkanal.
- Kliendi kaardil saab valida, kas e-tellimus loob müügitellimuse või koondmüügitellimuse.

##### Versioon 21.5.24074.9
- Väljastatud e-dokumendi ReceiverID täitmise loogika muutus vastavalt Telema soovitusele: ReceiverID ja Delivery Party Code peaksid olema samad.

##### Versioon 21.5.24071.0
- Valikuvõimalus, kas e-dokumentide loomine tehakse konteerimise käigus (valik EDI seadistuses) või hiljem tööjärjekorraga (R24007809).

##### Versioon 21.5.23335.0
- MS lisas klientide ja hankijate registreerimisnumbri standardisse. EDI lahendus kasutab nüüd seda. Sellest tulenvalt ei ole enam nõutud sõltuvuseks Eesti lokalisatsiooni äriregistri äpp.

##### Versioon 17.0.23083.0
- E-dokumendid vajavad üsna palju salvestusruumi ja on tihti baasis ühed suuremad tabelid. Vanad e-dokumendid saab nüüd kustutada läbi "Säilitamise poliitika" funktsionaalsuse.

##### Versioon 17.0.23076.0
- Telema soovil tühistatakse e-dokument, mille saatmisel tekib veakood 0 ehk järgmised tüüpvead:
  - tundmatu saatja 
  - tundmatu saaja 
  - puuduv link saatja ja saaja vahel 
  - valideerimise viga 
  - duplikaat
  
  Tühistamine tähendab, et lõpetatakse dokumendi edasised saatmiskatsed.

##### Versioon 17.0.23072.0
- Lisandus Web Folders funktsionaalsus, mis võimaldab failivahetust on-prem serveritega. Serveris kus asub failikaust, tuleb see välja jagada IIS Virtual Directory-na ning aktiveerida WebDAW Publishing, Directory Browsing ja Basic Authentication.

##### Versioon 17.0.22311.0
- Müügidokumentidele on lisatud OrderParty blokk, lisaks senistele BuyerParty ja DeliveryParty blokkidele. See tähendab, et toetatud on kõigi kolme osapoole: Ostja, Maksja ja Saaja väljastamine.

##### Versioon 17.0.22259.0
- Telema seadistuses saab määrata "Tuvstamata kauba nr". Sel juhul ei lähe sissetulev dokument tõrkesse kui kaupa ei leita, vaid kasutatakse seda.
- E-dokumendid vajavad üsna palju salvestusruumi ja on tihti baasis ühed suuremad tabelid. Mahu vähendamiseks pea poole võrra ei eraldata enam XML-ist PDF-i ja ei salvestata seda eraldi. Kasutuskogemust muudatus ei mõjuta - PDF-i vaatamisel loetakse see sel samal hetkel XML-ist välja ning kuvatakse.

##### Versioon 17.0.22185.0
- Lisandus teavituslahendus. Seadistuses saab määrata e-meili aadressi(d), keda teavitatakse, kui e-dokumendi käsitlemine ebaõnnestub (nii sisse kui välja suunal).  
  
##### Versioon 16.0.22103.0
- Uus dokumendi liik: **Müügitellimuse kinnitus**.
- Uus sündmus **OnBeforeModifySalesHeader** sissetuleva müügitellimuse käsitlemisel.
- Uus sündmus **OnBeforeSalesLineInsert** sissetuleva müügitellimuse käsitlemisel.
- Uus sündmus **OnAfterSaveSalesOrderLine** sissetuleva müügitellimuse käsitlemisel.
- Uus sündmus **OnAfterSaveRecAdv** sissetuleva tarnekinnituse käsitlemisel.
- Uus sündmus **OnAfterModifySalesLineRecAdv** sissetuleva tarnekinnituse käsitlemisel.

##### Versioon 16.0.21361.0
- Litsentsikontroll uuendatud oauth autentimisele

##### Versioon 16.0.21356.0
- Äpi nimi muutus: "Telema & Edisoft EDI"

##### Versioon 16.0.21285.0
- BC19 tugi
- GTIN välja tugi
- Kauba viidete tugi (lisaks ristviidetele)

##### Versioon 15.0.21235.0
- Parendatud tarne sidumist arvega 
  
##### Versioon 15.0.21216.0
- Vastavalt Telema soovitusele on e-arve ReceiverID elemendi väärtus "Maksja-kliendi nr." asemel "Ostja-kliendi nr.".
  
##### Versioon 15.0.21189.0
- Edisoft opertaatori tugi

##### Versioon 15.0.21122.1
- Kliendi kaardil uus valik **Saateleht hindadeta**

##### Versioon 15.0.21122.0
- eFlow dokumendikviitungit ei väljastatud konteerimisel. Parandatud.
- Uus sündmus **OnBeforeSaveSalesOrderLine** sissetuleva müügitellimuse käsitlemisel.
- Uus sündmus **OnBeforeEDocCreateEntry** peale väljamineva müügidokumendi (arve, saateleht, kreeditarve) loomist.

##### Versioon 15.0.20315.0
- Uus väli "Luba kauba nr. kasutamist" kliendi ja hankija kaardil. Juhul kui kaupa ristviite järgi ei tuvastatud, siis kasutatakse e-dokumendil olevat kauba numbrit.

##### Versioon 15.0.20314.0
- Veebiteenustel baseeruv otsekanal dokumendivahetuseks Business Central ettevõtete vahel.
- Uus dokumendi liik: **Ostutellimuse kinnitus**.

##### Versioon 1.0.19161.0
- Ostuarve: kauba mittetuvastamisel kulukonto tuvastamise funktsionaalsus ("Vastenda tekst kontoks" seadete alusel).
