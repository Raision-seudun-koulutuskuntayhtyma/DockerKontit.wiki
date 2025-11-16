# Sovelluksen luominen
Kokonaisen sovelluksen luomiseen sisältyy monia vaiheita repositorion luomisesta valmiin monikonttisovelluksen käynnistämiseen ja toiminnan monitorointiin. Seuraavassa vuokaaviossa on keskeiset vaiheet sovelluksen rakentamisessa:


![Vuokaavio](https://github.com/Raision-seudun-koulutuskuntayhtyma/DockerKontit/blob/dev-nodeapp/docs/pictures/Vuokaavio.png)

# 1. Kehitysympäristön luonti
Ensimmäisenä luodaan etärepositorio Githubiin ja kloonataan se paikalliselle koneelle. Jos koneeseen ei ole asennettu Node-ympäsitöä se ladataan osoitteesta https://nodejs.org/en/download/current.

# 2 . Package.json-tiedoston luominen
Sovelluksen perustiedot ja riippuvuudet selviävät `package.json` ja `package-lock.json`-tiedostojen perusteella. `Package.json`-tiedosto luodaan komennolla
```shell
npm init
```
Komento esittää kysymyksiä sovelluksesta ja repositoriosta. Myöhemmin kirjastojen lisääminen päivittää tiedostoa ja luo tarkemmin riippuvuuksia kuvaavan `package-lock.json`-tiedoston.

# 3. Riippuvuuksien asentaminen
Tarvittavat kirjastot asennetaan heti, kun on päätetty, mitä kirjastoja sovelluksessa käytetään. Asennus tapahtuu `npm install`- komentojen avulla:

```shell
npm install express expres-handlebars
npm install pg pg-pool
```
Riippuvuuksien lisäämisen jälkeen `package.json`-tiedosto näyttää seuraavalta

```json
{
  "name": "dockerkontit",
  "version": "1.0.0",
  "description": "Esimerkkisovellus docker-konttien rakentamisesta",
  "main": "app.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/Raision-seudun-koulutuskuntayhtyma/DockerKontit.git"
  },
  "keywords": [
    "Node.js",
    "Docker",
    "Postgresql"
  ],
  "author": "MikaV",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/Raision-seudun-koulutuskuntayhtyma/DockerKontit/issues"
  },
  "homepage": "https://github.com/Raision-seudun-koulutuskuntayhtyma/DockerKontit#readme",
  "dependencies": {
    "express": "^5.1.0",
    "express-handlebars": "^8.0.3",
    "pg": "^8.16.3",
    "pg-pool": "^3.10.1"
  }
}

```
# 4. Kehityksen aikainen tietokantapalvelin
Kehityksen aikana voidaan käyttää joko todellista tietokantapalvelinta tai asentaa samalla kontainerisoitu palvelin. Sen voi asentaa Docker Hub -repositoriosta.

<img alt="Docker Hub" src="https://github.com/user-attachments/assets/062774a7-cf8f-4e6d-9254-eab5126a75b7" />

Levykuvan dokumentaatiossa kerrotaan, mitä ympäristömuuttujia tarvitaan. Tietokantapalvelimen pääkäyttäjän salasana pitää määrittää käyttäen muuttujaa `POSTGRES_PASSWORD`

<img alt="Ympäristömuuttujan määritys" src="https://github.com/user-attachments/assets/36d1decb-2500-40e2-85f5-f4b67a41d1eb" />

# 5. Ympäristömuuttujat
Tietokantaan ja portteihin liittyvät asetukset määritellään `.env`-tiedostoon ja dokumentoidaan ne `development`-haaran ohjeisiin:

| Ympristömuuttuja | Arvo | Käyttötarkoitus |
|---|---|---|
`RUN_ENV` | `dev` tai `prod` | Kertoo käytetäänkö sovelluskehityksen (dev) vai tuotannon (prod) osoitteita ja porttinumeroita.
`POSTGRESQL_DEV_HOST` | `localhost` | Sovelluskehityksen aikainen koneen nimi, yhdistää tietokannan julkaistuun sokettiin (localhost:5433)
`POSTGRESQL_PROD_HOST` | `postgresql` | Tuotannossa Postgresql-kontin nimi ks. `compose.yml`.
`POSTGRESQL_USER` | `postgres` | Käyttäjätunnus, jolla muodostetaan yhteys PostgreSQL-palvelimeen 
`POSTGRESQL_USER_PASSWORD` | `Q2werty7` | Salasana `postgres`-käyttäjätunnukselle
`POSTGRESQL_DB` | `kontit` | Sovelluksen käyttämän tietokannan nimi, johon yhteys muodostetaan
`POSTGRESQL_CONTAINER_PORT` | `5432` | PostgreSQL-kontin julkaistu porttinumero
`POSTGRESQL_USER_PORT` | `5434` | PostgreSQL-kontin julkaistu porttinumero
`APP_CONTAINER_PORT` | `8080` | Sovelluksen porttinumero kontissa, käytetään tuotannossa porttinumerona
`APP_USER_PORT` | `8080` | Sovelluksen ulospäin näkyvä porttinumero, käytetään kehitysvaiheessa porttinumerona

Jotta `.env`-tiedostoa voidaan lukea, tarvitaan .env-kirjaston asennus komennolla `npm install dotenv`. Kirjaston asennuksen jälkeen moduuleihin, jotka käyttävät `.env`-tiedoston muuttujia, lisätään kirjaston lataus ja ympäristömuuttujien alustusfunktio, joka lukee ympäristömuuttujat `.env`-tiedostosta ja käyttöjärjestelmän ympäristömuuttujista.

```javascript
// Library for handling .env variables
const dotenv = require('dotenv');

...

// Intialize .env to access variables
dotenv.config();

```

# 6. Koodin kirjoittaminen

Kirjoitetaan ohjelmakoodi ja tehdään siihen tarvittavat viittaukset ympäristömuuttujiin. Seuraavassa esimerkissä luetaan tietokantayhteyden tiedot ympäristömuuttujista:

Ympäristömuuttujat on määritelty `.env`-tiedostoon seuraavasti:

```
RUN_ENV=prod
POSTGRESQL_USER=postgres 
POSTGRESQL_USER_PASSWORD=Q2werty7 
POSTGRESQL_DB=kontit
POSTGRESQL_DEV_HOST=localhost 
POSTGRESQL_PROD_HOST=postgresql
POSTGRESQL_CONTAINER_PORT=5432
POSTGRESQL_USER_PORT=5434
APP_CONTAINER_PORT=8080
APP_USER_PORT=8080
```
Asetukset luetaan `.env`-tiedostosta moduulissa `dbOperations.js`. Moduuli julkaisee ne käytettäväksi pääohjelmassa `app.js`. Tietokantapalvelin tiedot ovat erilaisia sovelluskehityksen ja tuotannon aikana. Tätä ohjataan ympäristömuuttujalla `RUN_ENV`. Tämän perusteella valitaan oikeat osoitteet ja porttinumerot.

```javascript
// A MODULE FOR ACCESSING POSTGRESQL DATABASES
// ===========================================

// EXTERNAL LIBARIES
// -----------------

// Library for handling .env variables
const dotenv = require('dotenv');

// Class for creating PG-pool objects using PG library
const Pool = require('pg').Pool

// SETTINGS
// --------

// Initialize .env for use and save variables to be exported
dotenv.config();
const currentEnv = process.env;

// Define variables to store database host name and port
let HOST = ''
let PORT = ''

// Read RUN_ENV to change between production and development
if (currentEnv.RUN_ENV == 'dev') {
    // Read development environment variables from .env
    HOST = currentEnv.POSTGRESQL_DEV_HOST; // localhost
    PORT = currentEnv.POSTGRESQL_USER_PORT; // 5434   
} else {
    // Read production environment variables
    HOST = currentEnv.POSTGRESQL_PROD_HOST; // Container postgresql
    PORT = currentEnv.POSTGRESQL_CONTAINER_PORT; // Container port 5432
};

// Define independent variables for connection settings
const DATABASE = currentEnv.POSTGRESQL_DB;
const USER = currentEnv.POSTGRESQL_USER;
const PASSWORD = currentEnv.POSTGRESQL_USER_PASSWORD;

// Database connection settings
const connection = {
    host: HOST,
    port: PORT,
    database: DATABASE,
    user: USER,
    password: PASSWORD
};

// Create a new Pool object for queries
const pool = new Pool(connection);

...

// Export properties and functions needed by the main app
module.exports = {currentEnv, connection, getContainerData}
```
# 7. Dockerfile-tiedosto
Imagen muodostaminen tapahtuu `Dockerfile`-tiedoston perusteella. Tiedoston sisältö on seuraava:

```dockerfile
# Load Node.js LTS version based on Debian Trixie
FROM node:lts-trixie-slim

# Create application directory even if does not exist
RUN mkdir -p /opt/kontti

# Give ownership of the application directory to the node user
RUN chown -R node:node /opt/kontti

# Set working directory
WORKDIR /opt/kontti

# Copy package.json and package-lock.json files
COPY --chown=node:node package*.json ./

# Change to node user
USER node

# Install application dependencies
RUN npm install

# Copy application source code
COPY --chown=node:node . .

# Expose application port
EXPOSE 8080

# Start the application
CMD [ "node" , "app.js" ]

    
```
# 8. Verkot ja taltiot
Sovelluksen luominen luo uuden verkon kontteja varten, joten erillistä verkkomääritystä ei tarvita. Jotta tietokantaan tallennetut tiedot eivät poistuisi mahdollisen tietokantakontin uudelleen rakentamisen yhteydessä, tarvitaan taltio tietojen pysyvään säilytykseen. Se luodaan **Docker Volume**-taltiona ja sen nimeksi annetaan `db`. Luonti tehdään Docker compose komennolla.

# 9. Docker Compose
Sovelluksen ja sen tietokantapalvelimen kontit luodaan samalla kertaa määrittlemällä `compose.yml`-tiedosto. Siinä kerrotaan, mitä kontteja (services) luodaan ja mitä asetuksia ne käyttävät. Tiedoston sisältö on seuraava:

```yaml
version: '3.8'
services:
  postgresql:
    image: postgres:18-trixie
    ports:  
      - "5434:5432"
    environment:
      - POSTGRES_PASSWORD=Q2werty7
    volumes:
      - db:/var/lib/postgresql
  app:
    build:
      context: .
      dockerfile: Dockerfile
    env_file: ./.env  
    ports:
      - "$APP_USER_PORT:$APP_CONTAINER_PORT"
    depends_on:
      - postgresql
    command: node app.js
volumes:
  db:
```
Jos tietokantapalvelimen levykuvaa ei ole aikaisemmin ladattu, pitää kirjautua Docker Hub -repositorioon. Jos lataus on tehty, kontti luodaan aiemmin ladatusta kuvasta. Varsinaisen sovelluksen `app` ohjeissa määritellään `build`-lohkossa juurihakemisto `.` ja tiedosto `Dockerfile` joiden perusteella kontti luodaan. Ympäristömuuttujien hakemiston nimi ja sijainti kerrotaan `env_file`-lohkossa. Jotta sovellus toimisi oikein määritellään, että tietokantopalvelun on oltava käynnissä ennen sovellusta `depends_on`-lohkossa. 

Tietokantapalvelimen `volumes`-lohkossa kerrotaan, että hakemiston `/var/lib/postgresql` sisältö tallennetaan taltioon `db`. Varsinainen taltio luodaan viimeisessä lohkossa `volumes`. Sen pitää olla samalla tasolla `services`-lohkon kanssa.

> :bulb: PostgreSQL-palvelimen ympäristömuuttujiin voi lisätä `LANG=fi_FI.utf8` -rivin, jolloin tietokannat käyttävät oletuksena oikeaa aakkostusta.

# 10. Sovelluksen luominen
Sovelluksen voi luoda projektihakemiston juuressa komennolla `docker compose up` tai Visual Studio Coden Dockerlaajennuksen avulla klikkaamalla `compose.yml`-tiedostossa näkyvää `Run All Services`-linkkiä.

![Docker laajennuksen Compose-työkalu](https://github.com/Raision-seudun-koulutuskuntayhtyma/DockerKontit/blob/dev-nodeapp/docs/pictures/Compose.png)