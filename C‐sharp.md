# C#
C# on C-kielten perheeseen kuuluva käännettävä ohjelmointikieli. Se on rakennettu alunperin Microsoftin ekosysteemiä ajatellen. Alkuperäisenä ajatuksena on ollut luoda perus C-kieltä joustavampi , mutta C++-kieltä yksinkertaisempi ohjelmointikieli kaupallishallinnollisten sovellusten rakentamiseen. Nykyisin kielellä voi tehdä myös pelejä.

Kielellä voi luoda konsolisovelluksia (console applications), ja graafisen käyttöliittymän omaavia ohjelmia. Windows-ekosysteemissä läytetään kahta eri työvälinettä Windows Forms perinteisiin toimistosovelluksiin Windows-alustalle ja Windows Presentation Foudation (WPF).

C# on oliokieli (object oriented programming, OOP). Siinä kaikki ohjelmointi tehdään luokkien (class) avulla. Ne ovat myöhemmin muodostettavien olioiden malleja. Olioilla on ominaisuuksia (property) ja metodeja (method). Esim. voimme määritellä luokan ihmiselle ja määritellä, että hänellä on ominaisuuksia, kuten:

* ikä
* pituus
* paino
* silmien väri

Terminologisesti luokassa ominaisuuksia kutsutaan kentiksi (field) ja vasta luokasta johdetussa (instantiated) oliossa niitä kutsutaan ominaisuuksiksi. Luokkaan voidaan myös määritellä funktioita, joita olio-ohjelmoinnissa kutsutaan metodeiksi (method). Metodien avulla olio tekee jotain: suorittaa laskutoimituksen, tallentaa tietoja tiedostoon tms. 

Kun luokkaan tai ylipäänsä C#-ohjelmaan määritellään ominaisuuksia ne ovat muuttujia (variable). Käännettävissä ohjelmointikielissä muuttujien tietotyyppi on määriteltävä (type definition) ennen kuin muuttujalle annetaan arvo. Useimmissa tulkkikielissä tyyppi määräytyy silloin, kun muuttujalle annetaan arvo (set value).

## Yksinkertaiset tietotyypit

| Englanti | Suomi | Käyttötarkoitus |
|---|---|---|
int (integer) | kokonaisluku (32 bittiä, mukana etumerkki) | Numerot ilman desimaaliosaa, esim. 5
long | kokonaisluku (64 bittiä, mukana etumerkki) | Pitkät numerot lol 
char (character) | kirjain | Yksittäinen merkki, esim "K", huomaa kirjoitusasun lainusmerkit
string | merkkijono | Useammasta kirjaimesta koostuva teksti, esim. "Mika", voidaan myös käyttää puolilainausmerkkejä tarvittaessa, esim 'Ulla "Kyylä" Taalasmaa'yms
bool (boolean) | totuusarvo | Boolen algebran totuusarvot tosi (true), epätosi (false). Muista pienellä!
decimal | desimaaliluku | suurin numeerinen tarkkuus max 29 numeroa
float | perustarkkuuden liukuluku | tarkkuus max 9 numeroa
double | kaksoistarkkuuden liukuluku | tarkkuus max 17 numeroa

> :bulb:  Kokonaislukuja on useita. Jos haluaa pelkästään positiivisia lukuja, voi lisätä tietotyypin eteen u-kirjaimen (unsigned, etumerkitön). Tämän eteen voi vielä lisätä n-kirjaimen (native), jolloin saadaan käyttöjärjestelmän maksimi.

Täydellinen dokumentaatio löytyy: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types




