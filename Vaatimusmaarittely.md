# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhmät-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](#sidosryhmäkuva-stakeholder-map)
* [Asiakaspolku](#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](#yleiset-käyttötapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](#palveluun-liittyvät-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](#palveluun-liittyvät-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](#palvelu-mockup-prototyyppi)
* [Viestiyhteyskaavio](#viestiyhteyskaavio)
* [Tärkeimmät ominaisuudet](#tärkeimmät-tunnistetut-ominaisuudet-features)
* [Testitulokset](#testitulokset)

## Johdatus



### Palvelukuvaus

JAMKin uusi sähköinen opinnäytetyön arviointityökalu, joka toimii sovelluksena jolla pyritään helpottamaan ja nopeuttamaan opinnäytetyön arviointia.
 

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen, koulutusvastaava

### Vaatimusmäärittelyn toimittaja

Toni Erola K8851


## Asiakastarina

Roope Ruttunen on saanut tilaajalta opinnäytetyön aiheen ja koulutusvastaavalta hyväksynnän aiheeseen. Roope alkaa työstämään opinnäytetyötä kunnes saa sen valmiiksi. Roope siirtyy palauttamaan työn opinnäytetyön arviointisovellukseen. Roope kirjautuu sisään ja palauttaa työn. Päiviä kuluu ja Roope saa sähköpostiin ilmoituksen, että opinnäytetyöstä on tullut kommentteja. Roope kirjautuu uudelleen ja huomaa, että ohjaajat ovat antaneet kommentteja ja parannusehdotuksia opinnäytetyöstä. Roope korjaa tarvittavat korjaukset ja palauttaa työnsä uudelleen. Päiviä kuluu kunnes Roope saa ilmoituksen sähköpostiin opinnäytetyön tuloksesta. Roope kirjautuu sisään ja lukee arvostelut ja on onnellinen kun on valmistunut.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
Profiilikuvaukset tämän linkin alla:
[Asiakasprofiilit](https://github.com/ErolaT/ttos0100/wiki/Asiakasprofiilit)

## Sidosryhmäkuva (Stakeholder map)

![](https://github.com/ErolaT/ttos0100/blob/master/Sidosryhm%C3%A4.png?raw=true)

## Asiakaspolku (Customer Journey)
Opiskelija on saanut tilaajalta opinnäytetyön aiheen ja koulutusvastaavalta hyväksynnän aiheeseen. Opiskelija työstää opinnäytetyönsä valmiiksi jonka jälkeen siirtyy kirjautumaan opinnäytetyön arviointisovellukseen jonne palauttaa työnsä. Opinnäytetyö tarkistetaan, jos jotain korjattavaa, ohjaajat antavat palautetta työstä jonka jälkeen opiskelija korvaa vaadittavat virheet ja kirjautuu ja palauttaa opinnäytetyönsä uudelleen. Tämä toistetaan niin kauan kunnes tarkistuksessa ei näy puutteita jonka jälkeen valmistuneesta työstä ilmoitetaan sähköpostiin. Lopullisen arvioinnin antaa ohjaajat, vertaisopiskelija, tilaaja, koulutusvastaava ja opiskelija itse. Opiskelija saa arvosanat työstään. Opiskelija on valmistunut.

![](https://github.com/ErolaT/ttos0100/blob/master/Journey.png?raw=true)

## Yleiset käyttötapaukset (General Use Cases)

| Use caset |
| :-: |
| ![](https://github.com/ErolaT/ttos0100/blob/master/Untitled%20Diagram2.png) |
| [Opinnäytetyön palautus](https://github.com/ErolaT/ttos0100/wiki/Use-case-1) |
| ![](https://github.com/ErolaT/ttos0100/blob/master/Untitled%20Diagram3.png) |
| [Opinnäytetyön arivointi](https://github.com/ErolaT/ttos0100/wiki/Use-case-2) |

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Sovelluksessa täytyy olla "help" painike | 
| REQ002 | Sovelluksen tulee kuitata palautus | 
| REQ003 | Sovelluksen täytyy lähettää palautuksesta ilmoitus sähköpostitse ohjaajille | 
| REQ004 | Sovellukseen täytyy kirjautua ensin ennen palautusta |
| REQ005 | Sovelluksen täytyy toimia eri selaimilla |
| REQ006 | Oppilaan pitää pystyä seuraamaan arvioinnin tilaa | 
| REQ007 | Oppilaan pitää pystyä kirjaamaan tilaajan tiedot | 
| REQ008 | Ohjaajien pitää pystyä lähettämään palautetta | 
| REQ009 | Sovellukseen voi ladata Word-tiedoston tai pdf-tiedoston |
| REQ010 | Käyttäjän täytyy pystyä muuttamaan salasana |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus |
| :-: | :-: |
| NREQ001 | Sovelluksen täytyy toimia JAMKin ulkopuolella |
| NREQ002 | Sovelluksen täytyy toimia kellonajasta riippumatta |
| NREQ003 | Sovelluksen ulkoasun täytyy olla sopiva |
| NREQ004 | Varmuuskopiointi oleellista |
| NREQ005 | Sovelluksella täyty olla pääsy JAMKin rekisteriin |

### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | Ruuhkanhallinta vaaditaan | 
| REQ00x | Viive ei saa ylittää 500ms |

### Tietoturva?

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | Yhteyden täytyy olla salattu |
| REQ00x | Todennus kaksivaiheinen |

## Palvelu MockUp-prototyyppi

[Prototyyppi](https://www.fluidui.com/editor/live/preview/p_1ZpFEF9R2XMcveQ5ywTCd15eiHLAWEWP.1490647720120)

## Viestiyhteyskaavio

![](https://github.com/ErolaT/ttos0100/blob/master/Viestiyhteyskaavio.PNG)

## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus |
| :-: |
| [Ominaisuus 1 / Opinnäytetyön palautus](https://github.com/ErolaT/ttos0100/wiki/Feature-1) |
| [Ominaisuus 2 / Opinnäytetyön arviointi](https://github.com/ErolaT/ttos0100/wiki/Feature-2) |
| [Ominaisuus 3 / Ohjeet](https://github.com/ErolaT/ttos0100/wiki/Feature-3) |

## Testitulokset

### Testattavuus

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ00x | [Testi 1 / Kirjautuminen](https://github.com/ErolaT/ttos0100/wiki/Testitapaus-1) |
| REQ00x | [Testi 2 / Työn palautus](https://github.com/ErolaT/ttos0100/wiki/Testitapaus-2) |
| REQ00x | [Testi 3 / Toimivuus eri selaimilla](https://github.com/ErolaT/ttos0100/wiki/Testitapaus-3) |
| REQ00x | [Testi 4 / Arvosanan kirjaus](https://github.com/ErolaT/ttos0100/wiki/Testitapaus-4) |
| REQ00x | [Testi 5 / Ohjeet](https://github.com/ErolaT/ttos0100/wiki/Testitapaus-5) |


