## Käyttäjätunnuksen luonti

Käyttäjä pystyy kirjautumaan palveluun saamallaan tunnuksella ja nimellään

## Kuva

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/Actor%20ja%20case.png)




###Laatija	Ossi Hytönen

  * 10.3.2017 / V 1.01.1
  * Prosessi: Järjestelmään kirjautuminen

	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * Arvioinnin suorittaja:	Luku- ja kirjoitusoikeudet
  * pääkäyttäjä:	Kaikki oikeudet

### Esitiedot/ehdot	

  * Järjestelmän etusivulta pääsee kirjautumaan järjestelmään annetulla tunnuksella, joka on tullut sähköpostiin. Järjestelmään pystyy myös antamaan nimen, joka helpottaa myöhempää tunnistamista(ei ole pakollinen).Tunnistautumisen jälkeen järjestelmä avaa arviointilomakkeen databasesta.  	
  
### Käyttötapauksen kuvaus

  * 1	Käyttäjä syöttää Tunnusluvun jonka hän on saanut sähköpostissa.
  * 2	Järjestelmä avaa tunnuslukua vastaavan lomakkeen databasesta.
  * 3	lomake avautuu käyttäjälle
P1
  * 4	Käyttäjä lähettää arviointilomakkeen lähetä napilla
  * 5	järjestelmä tallentaa arviointilomakkeen databaseen

### Poikkeukset
 
   * P1	
Käyttäjä haluaa keskeyttää arviointiprosessin jotenka hän painaa keskeytä painiketta ja arviointipohja tallentuu databasee, mutta sitä ei merkata valmiiksi vaan se jää kesken statukselle.

### Lopputulos	

Käyttäjä saa tehtyä arvioinnin ja arviointilomake tallentuu databaseen.

v1 Käyttäjän pitää pystyä keskeyttämään palvelu
v2 Käyttäjän pitää pystyä jatkamaan arviointia myöhemmin

### Käyttötiheys
Kirjautumisia on eniten keväällä (noin 1000 kertaa/kk ), mutta muutamia voi ilmestyä ympäri vuotta

# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!
