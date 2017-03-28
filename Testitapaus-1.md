# Testitapaus ID : TCID1234

* Testitapauksen suunnittelija: Henkka Hörö
* Testitapauksen hyväksyjä: Teemu Testimies
* Luontipvm : 26.02.2017

Päivityshistoria

    versio 0.1 - 26.02.2017 - Narsuman - testitapaus luotu

# Testitapauksen kuvaus

Testataan sovelluksen kirjautumista

# Lähde testille

# Minkä pohjalta testi on suunniteltu?

Vaatimus:

* REQ004 Sovellukseen täytyy kirjautua ensin ennen palautusta
* NREQ002 Sovelluksen täytyy toimia kellonajasta riippumatta

# Alkutilanne (Pre-state):

* Käyttäjällä on tunnukset luotuna

# Testiaskeleet (Test Steps)

1. Step
* Käyttäjä siirtyy opinnäytetyön arviointityökalun etusivulle
2. Step
* Käyttäjä syöttää käyttäjätunnuksen/sähköpostin ja salasanan
3. Step
* Sovellus tunnistaa käyttäjän ja vertaa sitä JAMKin rekisteriin
4. Step
* Kättäjä on kirjautunut sovellukseen

# Huomioitava testin aikana

* Jos käyttäjä ei muista salasanaa voi käyttäjä palauttaa salasanan

# Testin lopputilanne (End-State)

Testitulokset olivat positiiviset. Ei virheitä.

# Testin tulos (Pass/Fail Criteria):

* PASS
