
<img alt="Kontainerisointi3" src="https://github.com/user-attachments/assets/8ef2b878-d791-4dc1-9c9a-e74fca50ec13" />

_Kontainerisoinnilla (Containerization) tarkoitetaan tekniikkaa, jolla sovellus (application), sen käyttämät kirjastot (library) ja muut riippuvuudet (dependency) pakataan yhteen käyttöjärjestelmästä riippumattomaan pakettiin (container image). Paketeista voidaan luoda ajettavia sovelluksia lataamalla ne ajoympäristöön (container engine), josta on tehty omat versionsa eri laite- ja käyttöjärjestelmäalustoille. Perinteisessä virtualisoinnissa luodaan virtuaalikone, joka sisältää täydellisen käyttöjärjestelmän ja virtualisoidun laitteiston sovellukselle. Sovelluksen vaatimat tietovarastot ja komponenttikirjastot pitää luoda ja asentaa käyttöjärjestelmän vaatimusten mukaisesti. Perinteinen virtuaalikoneen avulla toteutettu järjestelmä vaatiin yleesä runsaasti käyttöjärjestelmäkohtaisia konfiguraatiomuutoksia. Konttiteknologioiden avulla luoduissa sovelluksissa riittää, että asennetaan ajoympäristö, esim. Docker, todelliseen käyttöjärjestelmään (host operating system). Sovelluksen kuvan (image) mukana tulee käyttöjärjestelmän tarpeelliset peruskomponentit ja riippuvuudet. Tarvittavat tietovarastot ja taustapalvelut, kuten web-palvelimet, voidaan asentaa erillisinä kontteina. Niiden yhteistoimintaa säädellään konfiguraatiolla, joita hallitaan ns. orkestrointityökalun (orchestrator) avulla. Kontainerisoinnilla sovelluksen käyttämät kirjastot ja järjestelmäasetukset eivät vaikuta muiden sovellusten toimintaan ja sovelluksen asentaminen yksikertaistuu._

# Virtualisointi
Virtualisoinnissa luodaan erillinen suojattu ajoympäristö fyysiseen laitteeseen. Perinteisessä virtualisoinnissa osa tietokoneen resursseista: prosessoriytimistä, keskusmuistista leveytilasta ja I/O-laitteistta otetaan virtualisointiohjelmalla (hypervisor) luotavan ohjelmallisen tietokoneen käyttöön. Tarkoitukseen sopivia ohjelmistoja on useita, esim. **Hyper-V**, **VMWare**, **KVM** ja **VirtualBox**. Näitä käytettäessä määritellään ensin, mitä fyysisen koneen (host) resursseja annetaan virtuaalikoneen (guest) käyttöön. Kun laitteisto on määritelty, asennetaan käyttöjärjestelmä lähes samalla tavalla kuin se asennettaisiin fyysiseen koneeseen. Käyttöjärjestelmän asennuksen jälkeen asennetaan tarvittavat palvelut, kuten tietokannat tai web-palvelimet. Lopuksi asennetaan ohjelmointityökalut ja niiden riippuvuudet sekä tuodaan varsinaisen sovelluksen lähdekoodi. Esimerkki VMWaren avulla virtualisoidun Django-sovelluksen tekemisestä löytyy [Django-Debian-repositoriosta](https://github.com/TiViOpetus/Django-Debian/wiki/1.-Debian).

Perinteisessä ratkaisussa asentamiseen tarvitaan runsaasti aikaa ja erilaisia konfiguraatioita joudutaan muokkaamaan käyttööoton yhteydessä. Koska virtuaalikoneeseen asennetaan käyttöjärjestelmä kokonaisuudessaan, resursseja tarvitaan enemmän. Tästä syystä kontainerisointi on lisännyt suosiotaan vaihtoehtoisena virtualisointitekniikkana. HyperVisor-ohjelmiston korvaa konttien ajoympäristönä toimiva ohjelmisto, kuten **Docker** tai **Proxmox**. Siinä luodaan sovelluksia, jotka sisältävät minimalistisen käyttöjärjestelmän, joka koostuu lähinnä Linux-ytimestä. Resursseja tarvitaan vähemmän ja useimmissa tapauksissa voidaan käyttää valmiiksi rakennettuja kontteja, jotka sisältävät halutut palvelut tai ohjelmistoympäristöt. Esim. Node.js tai Python ja palvelut, kuten PostgreSQL ja NGINX löytyvät valmiiksi rakennettuina kontteina, joita voidaan hyödyntää melko vähäisillä konfiguraatiomuutoksilla.


![virtuaalikone vs kontti](https://github.com/Raision-seudun-koulutuskuntayhtyma/DockerKontit/blob/dev-nodeapp/docs/pictures/ContainerVsVM.png)


## Virtuaalinen laitteisto
Molemmissa virtualisointitekniikoissa tarvitaan taltioita ja verkkoja, joiden avulla virtualisoidut sovellukset pystyvät keskustelemaan keskenään sekä isäntäkäyttöjärjestelmän kanssa. Virtuaalisen verkon avulla sovellukset pystyvät lähettämään dataa toisilleen ja se mahdollistaa myös käyttäjien kommunikoinnin sovellusten kanssa vaikkpa selaimen avulla. Terminologia vaihtelee virtulisointialustojen tai kontainerisointisovellusten välillä. Verkkoa voidaan kutsua virtuaaliverkoksi (Virtual Network) tai virtuaalikytkimeksi (Virtual Switch) tai siitä voidaan yksinkertaisesti käyttää pelkkää nimitystä verkko (Network). Virtuaalikoneet tai kontit saattavat myös tarvita yhteisiä taltioita datan tallentamiseen ja lukemiseen. Taltiosta käytetään yleensä termiä Volume tai Virtual Disk. Erityisesti Docker-sovelluksissa on taltioilla on merkittävä rooli datan säilyvyyden ylläpitämisessä.

Perinteisissä virtuaalikoneissa voidaan määritellä lähes kaikki fyysisen laitteiston komponentit virtuaalikoneen käyttöön. On myös mahdollista joissakin tapauksissa käyttää virtuaalikoneessa laitteita, joita ei ole fyysisessä laitteistossa. Kontainerisoidut sovellukset sen sijaan eivät yleensä käytä muita resursseja kuin verkkoja ja taltioita.

# Kontainerisoinnin käsitteitä
Konttipohjaiseen virtualisointiin liittyy joukko käsitteitä, jotka on hyvä tuntea ohjeiden ja konfiguraatiotiedostojen ymmärtämiseksi. Keskeiset Docker-ympäristön käsitteet on lueteltu seuraavassa taulukossa.

| Käsite | Merkitys tai tarkoitus |
|---|---|
Image | Levykuva: tiedosto, joka sisältää tiedot kontin muodostamista varten
Container | Levykuvan perusteella rakennettu kontti, joka sisältää halutun sovelluksen ja sen riippuvuudet
Run | Luoda uusi kontti levykuvasta
Start | Käynnistää aiemmin luotu kontti
Stop | Pysäyttää aiemmin luodun kontin suorittamien
Volume | Taltio: hakemisto, johon virtualisoitu sovellus voi tallentaa pysyvästi isäntäkäyttöjärjestelmässä
Pull | Ladata levykuva Docker Hub -repositoriosta
Push | Ladata levykuva Docker Hub -repositorioon
Stats | Tiedot kontin käyttämistä järjestelmäresursseista