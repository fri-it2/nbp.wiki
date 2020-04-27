pa ob programiranju nepoznanega EPROMa najprej poskusimo
z nizjo napetostjo, saj bi napetost 21V takoj unicila
12.5V EPROM. Pri tem velja opozorilo, da so skoraj vsi 27256
EPROMi prirejeni za 12.5V programiranje, tudi tisti brez
crke A na koncu oznake.
     Nadalje je treba v menuju navesti ime zapisa. Tak zapis
mora obstajati v RAMu racunalnika, ce hocemo EPROM programirati
oziroma preverjati njegovo vsebino. Ce pa hocemo precitati
vsebino EPROMa, bo program sam na novo ustvaril tak zapis v
RAMu. Ker pogosto ne citamo, programiramo ali preverjamo
celotnega EPROMa, nastavimo dolzino podatkov v EPROMu z izbiro
3 v menuju programa. Ce v tej izbiri navedemo dolzino 0,
bo program EPR sam nastavil dolzino enako dolzini zapisa v
RAMu oziroma najvec, kar se da stlaciti v izbrano vrsto EPROMa.
V redkih sucajih je treba zapeci podatke v EPROM z zacetnim
naslovom razlicnim od 0: temu namenu sluzi parameter 4.
     Z izbiro 5 bo program EPR precital EPROM in ustvaril zapis
v RAMu z izbranim imenom. Ce zapis s takim imenom v RAMu ze
obstaja, potem program na ta ukaz ne naredi nicesar.
     Z izbiro 6 bo program skusal sprogramirati EPROM z
vsebino navedenega zapisa v RAMu. Ker traja programiranje
kar nekaj casa, program v spodnji vrstici sproti kaze naslov
v EPROMu, ki se trenutno programira. Ce nekega naslova ne more
sprogramirati, se tri zvezdice za naslovom zamenjajo s klicaji,
program pa pocaka na naso odlocitev. Ob pritisku tipke <FF>
ali <CTRL-L> bo program odnehal, ob pritisku katerekoli druge
tipke pa bo se enkrat poskusal sprogramirati isti naslov.
     Programiranje gre vedno po takoimenovanem hitrem ali
"inteligentnem" postopku: vsak naslov se programira le s
stevilom impulzov, ki zadosca za pravilno citanje vsebine. Ce
se po predpisanem najvecjem dopustnem stevilu impulzov dolocen
naslov se vedno noce sprogramirati, program javi napako s
tremi klicaji namesto zvezdic.
     Z izbiro 7 bo program primerjal vsebino EPROMa z zapisom
v RAMu in na koncu javil stevilo napak. Od tod pridemo nazaj v
menu s pritiskom tipke <CR>.
     Pri uporabi programa EPR se moramo zavedati, da so vse
casovne konstante v tem programu dolocene enostavno z zankami,
zato programa ne smemo poganjati hkrati z drugimi programi na
DSP racunalniku, ki uporabljajo prekinitve. Med programiranjem
EPROMa programa tudi ne smemo ustavljati s <CTRL-C> iz istega
razloga: na ta nacin lahko unicimo EPROM v pekacu. Ce izvajanje
programa moramo ustaviti med programiranjem EPROMa, potem to
storimo z RESET tipko racunalnika, EPROM pa bo potem treba
verjetno najprej pobrisati z UV zarnico in na novo zapeci.
     Z opisanim pekacem lahko programiramo vse EPROMe druzine
2764/128/256 in njihove CMOS izvedenke. Z enostavnim adapterjem
podnozja lahko pecemo tudi EPROMe 2716 (v nacinu 2764 v
programu EPR). Tak adapter sestavimo iz dveh podnozij s 24 in
28 nozicami. Podnozje s 24 nozicami zataknemo v spodnjih 24
nozic 28-polnega podnozja z izjemo nozic 18, 21 in 24 2716.
Nozico 27 (PGM\ pri 2764) povezemo preko logicnega inverterja
(1/6 74LS04 ali BC tranzistor in par uporov) na nozico 18
(CS\ pri 2716). Nozico 1 (Vpp pri 2764) povezemo na nozico 21
(Vpp pri 2716), nozico 28 (Vcc pri 2764) pa na nozico 24
(Vcc pri 2716). Pri tem se EPROMi 2716 programirajo brez
kakrsnihkoli tezav kljub temu, da niso bili prirejeni za
"inteligentni" postopek programiranja in da bi po podatkih
potrebovali programirno napetost Vpp 25V. Podobne adapterje
podnozja bi lahko naredili tudi za EPROMe 2732 in 27512, ki pa
se uporabljajo bolj poredkoma.
     S programom PARROT na DSP racunalniku in FM radijsko
postajo lahko naredimo repetitor-papigo, zato bom tu najprej
opisal, kaj to sploh je in kaj nam omogoca repetitor-papiga.
Obicajni repetitorji (predvsem FM, lahko pa so to tudi
linearni pretvorniki za vse vrste modulacij, na primer na
amaterskih satelitih) so narejeni tako, da istocasno oddajajo
sprejete signale na neki drugi frekvenci.
     Repetitor-papiga deluje tako, da si sprejeto sporocilo
najprej zapise in zapomni v svojem elektronskem spominu in ga
takoj, ko uporabnik konca oddajati, odda nespremenjenega na
isti ali pa na neki drugi frekvenci. Seveda je izvedljivost
repetitorja-papige omogocil sele razvoj cenenih elektronskih
spominskih sestavnih delov, saj tak repetitor zahteva res
dosti spomina, v velikostnem razredu 1 miljona bitov.
     Prvi repetitorji-papige so bili prirejeni samo za
digitalne komunikacije (packet-radio), saj se da tu shajati ze
z okoli 100 tisoc biti pomnilnika. Razvoj packet-radia je sel
seveda naprej in danasnji packet-radio repetitorji omogocajo
precej vec od navadne papige.
     Se vecji pomnilniki so omogocili izdelavo
repetitorja-papige, ki lahko naravnost snema in ponavlja
cloveski govor. Tudi na tem podrocju je bila razvita cela
vrsta razlicnih naprav: od elektronske papige - otroske igrace
s 256kbitnim pomnilnikom in moznostjo snemanja nekaj sekund
govora do pravih postnih predalov na racunalniku z nekaj
deset ali sto Mbajtnim trdim diskom, na katerega lahko
posnamemo kar dolga govorna sporocila v trajanju vec deset
minut. Ob vseh moznostih, ki jih ponuja tehnika, se je treba
seveda odlociti za napravo, ki je tudi koristna in uporabna.
Taka naprava je FM repetitor-papiga s pomnilnikom za okoli
30 sekund do 1 minute govora.
     V primerjavi z obicajnim FM repetitorjem ima
repetitor-papiga naslednjo slabo lastnost: radijski promet
preko takega repetitorja je dvakrat pocasnejsi, saj morajo
vsi udelezenci pocakati, da repetitor ponovi njihovo sporocilo.
Prednosti repetitorja-papige pa so naslednje:
(1) Moznost uporabe enega samega radiofrekvencnega kanala.
    Obicajni FM repetitor potrebuje dva kanala in to na
    standardiziranem razmaku frekvenc.
(2) Moznost uporabe katerekoli radioamaterske postaje s
    katerokoli anteno, antenskim predojacevalcem ali
    mocnostnim ojacevalnikom za oddajnik. Obicajni FM repetitor
    potrebuje locena sprejemnik in oddajnik oziroma dve
    postaji, zraven tega pa se dve loceni anteni oziroma
    drago in komplicirano kretnico (duplekser). Uporaba
    predojacevalcev in mocnostnih ojacevalcev ponavadi
    ni enostavna zaradi vdora signala oddajnika v sprejemnik.
(3) FM repetitor-papiga je tudi cenejsi in enostavnejsi, v
    izrednih razmerah (vojna, naravna nesreca) ga lahko postavi
    katerikoli radioamater. Repetitor-papiga se da izdelati
    tudi kot prenosna naprava le malo vecja od toki-vokija,
    ker ni potrebe po locenih antenah oziroma velikih in
    tezkih rezonatorjih antenske kretnice.
(4) Repetitor-papiga je enostaven za uporabo. Uporabnikom
    je treba razloziti le to, da pocakajo, da repetitor ponovi
    njihovo sporocilo. Uporabnik repetitorja-papige ima lahko
    katerokoli radijsko postajo, tudi tako, ki ne zmore
    sprejemati in oddajati na razlicnih frekvencah
    (na primer CB postajo).
(5) Repetitor-papiga omogoca poslusanje lastne modulacije
    vsem uporabnikom, kar je se posebej vazno pri delovanju v
    izrednih razmerah in pri krajnem dometu uporabljenih
    radijskih postaj. Uporabnik dobi tako takojsnjo potrditev
    o kvaliteti delovanja njegove radijske postaje.
(6) Koncno, repetitor-papiga takoj kaznuje dobro znana
    "repetitorska gobezdala" in "nakladace" in to na dva
    nacina: prvic, zmogljivost elektronskega pomnilnika omejuje
    dolzino monologov "nakladacev" na okoli eno minuto in
    drugic, gobezdala so prisiljena se enkrat poslusati
    lastno gobezdanje.
     Za pravi repetitor-papigo bi bilo seveda najbolj pametno
zgraditi ustrezno hardversko vezje, z ali brez mikroprocesorja.
Za repetitor-papigo ze obstajajo namenska integrirana vezja
tovarne Samsung (Korea) in sicer UM5100 za uporabo s staticnimi
RAM pomnilniki in UM93520A in UM93520B za uporabo s cenejsimi
dinamicnimi RAM pomnilniki.
     DSP racunalnik sicer med ostalim omogoca tudi zelo
kvalitetno izvedbo repetitorja-papige, je pa priblizno dvakrat
drazji od hardverske izvedbe. Kar hardverska izvedba ne
omogoca, je predvsem eksperimentiranje z razlicnimi parametri
papige: to lahko hitro in enostavno storimo samo na
racunalniku in temu je bil tudi namenjen program PARROT.
In ne nazadnje, repetitor-papigo bomo verjetno potrebovali v
izrednih razmerah, ko cena opreme ni tako vazna kot dejstvo,
da je prava oprema ob pravem casu na pravem mestu, se pravi v
rokah radioamaterjev, ki bojo na svojem DSP racunalniku pac
pognali ustrezni program.
     Delovanje programa PARROT je naslednje: program caka
na prihod nizkofrekvencnega signala z radijske postaje.
Ob prihodu NF signala program zacne s snemanjem v zapis v
RAMu racunalnika. Snemanje se zakljuci, ko preneha NF signal
oziroma ko zmanjka prostora v zapisu, program pa takrat
preklopi radijsko postajo na oddajo in odda celotno posneto
sporocilo. Zacetek in konec snemanja zato seveda zavisijo
od delovanje skvelca postaje. Ker je skvelc nezanesljiv
(motnje), mora biti algoritem tako prirejen, da je
repetitor-papiga uporaben tudi pri stalno odprtem skvelcu.
Zato je pametno omejiti cas snemanja na 30 sekund (najvec
1 minuto), po izteku katerega bo sel program nujno na
oddajo. Na ta nacin je tudi v slucaju motenj zakasnitev
sporocila se sprejemljiva.
     Menu programa PARROT je prikazan na Sliki 9. Program
zacne delovati takoj, ko ga pozenemo iz operacijskega
sistema, lahko tudi z autostart ukazom ob vklopu racunalnika.
Parametre nastavljamo tako, da odtipkamo ustrezno stevilko.
Program bo ob tem prekinil izvajanje in vprasal za vrednost
parametra oziroma ime zapisa. Ce zapis ne obstaja, ga lahko
ustvarimo z ukazom ":", racunalnik pa bo vprasal za zeljeno
dolzino novoustvarjenega zapisa. Ko odtipkamo zeljeno
vrednost parametra, ime ali dolzino zapisa, vnos zakljucimo
s pritiskom na tipko CR in program bo spet zacel delovati.
     Program omogoca nastavljanje vec razlicnih parametrov,
ceprav bi moral delovati z vecino radijskih postaj ze z
default parametri, ki jih nastavimo s pritiskom na tipko "0".
Od parametrov lahko posebej nastavljamo vzorcni frekvenci
pri snemanju in pri oddajanju sporocila. Visja vzorcna
frekvenca pomeni boljso kvaliteto zapisa, toda tudi vec
porabljenega pomnilnika. Pri tem 6400Hz se omogoca odlicno
kvaliteto govora, pri vzorcenju s samo 3200Hz pa se ze mocno
opazi pojav "robot voice". Ce vam vas glas iz papige ni vsec
in bi rajsi poslusali Bedanca ali Racmana Jako, potem lahko
nastavite dve razlicni vzorcni frekvenci za sprejem in oddajo.
     Nadalje se da nastaviti nivo signala, pri katerem se
papiga sprozi (level treshold) in vec casovnih parametrov.
Casovna enota za parametre je 128 ciklov ustrezne vzorcne
frekvence: pri 6400Hz znasa casovna enota 20ms. Pri tem je
"turn-on time" misljen potrebni cas govora, da papiga
sprozi snemanje, "turn-off time" pa najvecji dopustni cas
pavze v govoru, po katerem se papiga samodejno preklopi na
oddajo. "TX delay" ustreza istovetnemu parametru pri
packet-radiu: to je mrtvi cas postaje ob preklopu na oddajo.
"RX deaf time" pa je zakasnitev ob preklopu nazaj na sprejem,
da se papiga ne odzove na pok oziroma kratkotrajen sum
zaradi casovne zakasnitve skvelca postaje.
     Program PARROT potrebuje za delovanje tudi precej prostora
v pomnilniku, zato je ta pomnilniski prostor najlazje dolociti
kot zapis (file) v RAMu. Od dolzine zapisa in vzorcne frekvence
seveda zavisi najvecji mozni cas snemanja, po izteku katerega
repetitor-papiga mora na oddajo. Vsak vzorec zasede en bajt
pomnilnika, zato pri vzorcenju s 6400Hz potrebujemo za
30 sekund govora okoli 200 kilobajtov pomnilnika. Sam program
PARROT.EXE zaseda 19 kilobajtov, od tega pa so 4 kilobajti
rezervirani za pomozni pomnilnik za zakasnitev podatkov
(parameter "data delay"). Ta vmesni pomnilnik je potreben zato,
da na zacetku snemanja ne izgubimo prvega zloga besede, ki
povzroci zacetek snemanja, mrtvi cas na koncu pa je zato
ustrezno krajsi. Hardverski repetitorji-papige (tisti z
namenskim integriranim vezjem serije UM...) tega vmesnega
pomnilnika seveda nimajo.
     Sprotno delovanje programa PARROT je prikazano v vrhnjem
delu menuja: nivo vhodnega nizkofrekvencnega signala s
sprejemnika, stanje detektorja govora in stanje
repetitorja-papige: cakanje, snemanje oziroma oddajanje
posnetega sporocila. Pri snemanju in oddajanju se sproti
izpisuje tudi kolicina uporabljenega spominskega prostora.
     Program PARROT vedno oddaja posneto sporocilo s tocno
enakim nizkofrekvencnim nivojem, kot je bilo sporocilo
posneto. Pravilno modulacijo oddajnika zato nastavimo z
glasnostjo sprejemnika postaje (VOLUME 4 na FMRTXu za
6m/2m/70cm). Za zanesljivo delovanje repetitorja-papige
je treba pravilno nastaviti tudi skvelc radijske postaje.
Zanesljivega skvelca se zal ne da narediti z DSP racunalnikom,
ker vhodni filter poreze visoke frekvence NF spektra. Zato pa
bi se dalo programu PARROT dograditi tonski ali DTMF poziv
oziroma skvelc na podtonski pilot.


***************************************************************

Seznam slik:
------------
1. - Vmesnik za antenski rotator.
2. - Gornja stran tiskanine vmesnika za antenski rotator.
3. - Spodnja stran tiskanine vmesnika za antenski rotator.
4. - Razporeditev sestavnih delov vmesnika za antenski rotator.
5. - Pekac za EPROMe 2764/128/256.
6. - Tiskanina pekaca za EPROMe.
7. - Razporeditev sestavnih delov pekaca za EPROMe.
8. - Menu programa EPR.
9. - Menu programa PARROT.