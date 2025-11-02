# Sovelluksen luominen
Kokonaisen sovelluksen luomiseen sisältyy monia vaiheita repositorion luomisesta valmiin monikonttisovelluksen käynnistämiseen ja toiminnan monitorointiin. Seuraavassa vuokaaviossa on keskeiset vaiheet sovelluksen rakentamisessa:

<img alt="VirtualisointiVuo" src="https://github.com/user-attachments/assets/3233651f-1d6d-42ee-8783-9ea2a173316d" />

# 1. Kehitysympäristön luonti
Ensimmäisenä luodaan etärepositorio Githubiin ja kloonataan se paikalliselle koneelle. Jos koneeseen ei ole asennettu Node-ympäsitöä se ladataan osoitteesta https://nodejs.org/en/download/current.

# 2 . Package.json-tiedoston luominen
Sovelluksen perustiedot ja riippuvuudet selviävät `package.json` ja `package-lock.json`-tiedostojen perusteella. `Package.json`-tiedosto luodaan komennolla
```shell
npm init
```
Komento esittää kysymyksiä sovelluksesta ja repositoriosta. Myöhemmin kirjastojen lisääminen päivittää tiedostoa ja luo tarkemmin riippuvuuksia kuvaavan `package-lock.json`-tiedoston