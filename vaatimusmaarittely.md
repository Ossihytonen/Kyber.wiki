# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#Asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#Sidosryhmät ja profiilikuvaukset)
* [Sidosryhmäkuva](#Sidosryhmäkuva)
* [Asiakaspolku](#Asiakaspolku)
* [Yleinen käyttötapaus](#Yleinen käyttötapaus)
* [Yleiset toiminnalliset vaatimukset](#Yleiset toiminnalliset vaatimukset)
* [Yleiset ei-toiminnalliset vaatimukset](#Yleiset ei-toiminnalliset vaatimukset)
* [Palvelu MockUp](#Palvelu MockUp)
* [Tärkeimmät ominaisuudet](#Tärkeimmät ominaisuudet)
* [Julkaisun suunnitelma](#Julkaisun suunnitelma)
* [Palvelun/ohjelmiston arkkitehtuuri](#Palvelun/ohjelmiston arkkitehtuuri)
* [Testaus ja laadunvarmistus](#Testaus ja laadunvarmistus)
* [Lähteet](#Lähteet)

## Johdatus

### Palvelukuvaus
Palveluna toimii sähköinen opinäytetyön arviointilomake järjestelmä, joka lähettää automaattisesti arviointilomakkee ja vastaanottaa ne.

### Vaatimusmäärittelytyön tilaaja
Vaatimusmäärittelyn tilaa Karo Saharinen.

### Vaatimusmäärittelyn toimittaja
Vaatimusmäärittelyn toimittaa Ossi Hytönen.

## Asiakastarina
Opiskelija on suorittanut suurimman osan opintopisteistä ja valmistuminen alkaa olemaan ajankohtainen. Opiskelija etsii yrityksen, joka haluaa opiskelijan tekevän heille opinnäytetyön. Opinnäytetyön arviointi siirtyy ohjelman käsiin, joka lähettää arviointilomakkeet.
## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
* [Profiili: Anssi Autio](Profiili1_Anssi_Autio)
* [Profiili: Jaakko Java](Profiili2_Jaakko_Java)
* [Profiili: Helena Kuula](Profiili3_Helena_Kuula)
* [Profiili: Paavo Pekkarinen](Profiili4_Paavo_Pekkarinen)
* [Profiili: Hannu Huhtala](Profiili5_Hannu_Huhtala)
* [Ohjaajat](Ohjaajat)
* [Karo Saharinen](Karo)
* [Oppilaitos](Oppilaitos)

## Sidosryhmäkuva (Stakeholder map)

![](https://i.imgur.com/VFHKfZO.png)

## Asiakaspolku (Customer Journey)

![](https://i.imgur.com/7M5cAD7.png)

## Touchpoint
![](http://i.imgur.com/iF3udPC.png)

* [Tunnuksen luonti](tunnuksenluonti)
* [Arvioinnin keskeytys](arvioinninkeskeytys)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Palvelulla pitää olla selkeä ja helppokäyttöinen ulkoasu | Toteutus | Koodaaja | 
| GENREQ002 | Palveluun tulee päästä kaikilla yleisillä selaimilla | Toteutus | Koodaaja | 
| GENREQ003 | Palvelussa tulee olla salattu yhteys | Tekninen | Koodaaja | 
| GENREQ004 | Palveluan pittää voida skaalautua hetkellisesti useammalle henkilölle  | Skaalaatuvuus | Ylläpitäjä ja koodaaja | 
| GENREQ005 | Palvelun tulee toimia mobiililaittella | Tekninen | Koodaaja | 
| GENREQ006 | Palvelusta saatuja tuloksia ei voi muuttaa jälkeenpäin | Tekninen | Koodaaja | 
| GENREQ007 | Ohjelman tulee varmistaa, että se tavoittaa oikean henkilön | Tietoturva | Koodaaja | 
| GENREQ008 | Ohjelman tulee lähettää vain arvioijille arviointi kaavake | Tietoturva | Koodaaja | 
| GENREQ009 | Ohjelmaa pitää pystyä ylläpitämään helposti | Tekninen | Koodaaja | 
| GENREQ010 | Palvelua pitää pystyä käyttää etänä | Tekninen | Koodaaja | 
| REQ00x | Palvelua pitää pystyä käyttämään etäältä | Käytettävyys | koodaaja | 
| REQ00x | Palvelulla tulee olla yksinkertainen ja helppo käyttää | Käytettävyys | Koodaaja | 
| REQ00x | Palvelua tulee pystyä käyttämään Linux, windows ja OS käyttöjärjestelmillä | Käytettävyys | Koodaaja | 
| REQ001 | Palvelussa tulee olla salattu yhteys | Tietoturva | Koodaaja | 
| REQ002 | Ulkopuoliset eivät voi päästä käsiksi arviointitulokseen | Tietoturva | Koodaaja | 
| REQ003 | Opiskelijan arviointi tietoja ei saa päästä vuotamaan ulkopuolisille | Tietoturva | Koodaaja |
| REQ00x | Palvelu ei saa kaatua kesken kaiken | Luotettavuus | koodaaja | 
| REQ00x | Palvelun tulee pysyä pystyssä vaikka siinä olisi enemmän käyttäjiä | Suorituskyky | Koodaaja | 
| REQ00x | Palvelun vaste ajat tulee olla pienet | Suorituskyky | Koodaaja | 
| REQ00x | Palvelu ei saa rasittaa selainta liikaa | Suorituskyky | Koodaaja |


## Yleiset käyttötapaukset (General Use Cases)

* [Tunnuksen luonti](tunnuksenluonti)
* [Arvioinnin keskeytys](arvioinninkeskeytys)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Järjestelmän pitää musituttaa jos arviota ei ole palautettu | muistutus | Koodaaja | 
| REQ002 | ylläpidon pitää pystyä muokkaamaan tietoja palveluun | tietojen hallinta | Koodaaja | 
| REQ003 | Arviointilomakkeessa pitää pystyä palaamaan edelliselle sivulle | käytettävyys | Koodaaja | 
| REQ004 | Arviointi pitää pystyä kesteyttämään ja sitä pitää pystyä jatkaa myöhemmin | Toiminnallisuus | Koodaaja | 
| REQ005 | Järjestelmän pitää kysyä käyttäjen sähköpostiosoite jos arviointi jätetään kesken | Toiminnallisuus | Koodaaja | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Palvelun tulee pysyä pystyssä vaikka siinä olisi enemmän käyttäjiä | Suorituskyky | Koodaaja | 
| REQ00x | Palvelun vaste ajat tulee olla pienet | Suorituskyky | Koodaaja | 
| REQ00x | Palvelu ei saa rasittaa selainta liikaa | Suorituskyky | Koodaaja | 

### Luotettavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Palvelu ei saa kaatua kesken kaiken | Luotettavuus | koodaaja | 


### Tietoturva


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Palvelussa tulee olla salattu yhteys | Tietoturva | Koodaaja | 
| REQ002 | Ulkopuoliset eivät voi päästä käsiksi arviointitulokseen | Tietoturva | Koodaaja | 
| REQ003 | Opiskelijan arviointi tietoja ei saa päästä vuotamaan ulkopuolisille | Tietoturva | Koodaaja | 


### Käytettävyys


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Palvelua pitää pystyä käyttämään etäältä | Käytettävyys | koodaaja | 
| REQ00x | Palvelulla tulee olla yksinkertainen ja helppo käyttää | Käytettävyys | Koodaaja | 
| REQ00x | Palvelua tulee pystyä käyttämään Linux, windows ja OS käyttöjärjestelmillä | Käytettävyys | Koodaaja | 


## Palvelu MockUp-prototyyppi

[linkki prototyyppiin](https://www.fluidui.com/editor/live/livePreview/cF9hc2FPeXBMTWJSN0RKdjg4VG5lTWViQ2dTYnFjNGk0bA==)

![](http://i.imgur.com/VGB7eE6.jpg)


## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


