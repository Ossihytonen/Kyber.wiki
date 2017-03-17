## Käyttäjätunnuksen luonti

Käyttäjä pystyy Keskeyttämaan arvioinnin

## Kuva

![](http://i.imgur.com/yQg3NNU.png)




###Laatija	Ossi Hytönen

  * 17.3.2017 / V 1.01.2
  * Prosessi: Arvioinni keskeyttäminen

	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * Arvioinnin suorittaja:	Luku- ja kirjoitusoikeudet
  * pääkäyttäjä:	Kaikki oikeudet

### Esitiedot/ehdot	

  * Järjestelmän etusivulta pääsee kirjautumaan järjestelmään annetulla tunnuksella, jotka on tullut sähköpostiin. Järjestelmään pystyy myös antamaan nimen, joka helpottaa myöhempää tunnistamista(ei ole pakollinen).Tunnistautumisen jälkeen järjestelmä avaa arviointilomakkeen databasesta. Jos käyttäjä haluaa keskeyttää arvioinni ja jatkaa sitä myöhemmin tulee sen olla mahdollista .  	
  
### Käyttötapauksen kuvaus

  * 1	Käyttäjä syöttää Tunnusluvun jonka hän on saanut sähköpostissa.
  * 2	Järjestelmä avaa tunnuslukua vastaavan lomakkeen databasesta.
  * 3	lomake avautuu käyttäjälle
  * 4   käyttäjä halkuaa keskeyttää arvioinnin
  * 5   Käyttäjä syöttää sähköpostiosoitteen johonka lähetetään tunnusluku uudelleen ja muistutus viesti siitä
  * 6   Käyttäjä kirjautuu järjestelmään tunnuksella
  * 7	Käyttäjä lähettää arviointilomakkeen lähetä napilla
  * 8	järjestelmä tallentaa arviointilomakkeen databaseen

### Lopputulos	

Käyttäjä saa tehtyä arvioinnin ja arviointilomake tallentuu databaseen.

v1 Käyttäjän pitää pystyä keskeyttämään palvelu
v2 Käyttäjän pitää pystyä jatkamaan arviointia myöhemmin

### Käyttötiheys
Kirjautumisia on eniten keväällä (noin 1000 kertaa/kk ), mutta muutamia voi ilmestyä ympäri vuotta

# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!
