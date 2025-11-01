
<img alt="Kontainerisointi3" src="https://github.com/user-attachments/assets/8ef2b878-d791-4dc1-9c9a-e74fca50ec13" />

_Kontainerisoinnilla (Containerization) tarkoitetaan tekniikkaa, jolla sovellus (application), sen käyttämät kirjastot (library) ja muut riippuvuudet (dependency) pakataan yhteen käyttöjärjestelmästä riippumattomaan pakettiin (container image). Paketeista voidaan luoda ajettavia sovelluksia lataamalla ne ajoympäristöön (container engine), josta on tehty omat versionsa eri laite- ja käyttöjärjestelmäalustoille. Perinteisessä virtualisoinnissa luodaan virtuaalikone, joka sisältää täydellisen käyttöjärjestelmän ja virtualisoidun laitteiston sovellukselle. Sovelluksen vaatimat tietovarastot ja komponenttikirjastot pitää luoda ja asentaa käyttöjärjestelmän vaatimusten mukaisesti. Perinteinen virtuaalikoneen avulla toteutettu järjestelmä vaatiin yleesä runsaasti käyttöjärjestelmäkohtaisia konfiguraatiomuutoksia. Konttiteknologioiden avulla luoduissa sovelluksissa riittää, että asennetaan ajoympäristö, esim. Docker, todelliseen käyttöjärjestelmään (host operating system). Sovelluksen kuvan (image) mukana tulee käyttöjärjestelmän tarpeelliset peruskomponentit ja riippuvuudet. Tarvittavat tietovarastot ja taustapalvelut, kuten web-palvelimet, voidaan asentaa erillisinä kontteina. Niiden yhteistoimintaa säädellään konfiguraatiolla, joita hallitaan ns. orkestrointityökalun (orchestrator) avulla. Kontainerisoinnilla sovelluksen käyttämät kirjastot ja järjestelmäasetukset eivät vaikuta muiden sovellusten toimintaan ja sovelluksen asentaminen yksikertaistuu._

# Docker-sovellus
**Docker** on kontainerisointi- ja ajoympäristö, joka mahdollistaa sovelluksen joustavan virtulisoinnin. Sovellusta varten luodaan Docker-ohjelmiston avulla Linux-ympäristö, johon asennetaan tarvittavat ohjelmointityökalut ja palvelut. Sovelluskehittäjä luo ohjelmakoodista ja sen riippuvuuksista, kuten kirjastoista ja moduuleista Docker **image**:n. Useimmista ohjelmointiympäristöistä on olemassa valmiit imaget, jotka sovelluskehittäjä voi ladata valmiiksi konfiguroituina paketteina **Docker Hub**-palvelusta. Testausta ja tuotantoa varten imagesta luodaan **kontti (container)**, jolla sovellusta ajetaan. Linux-ymäristöissä Docker toimii usein komentoriviltä. Windows- ja Mac-ympäritöissä käytetään pääasiassa **Docker Desktop**-sovellusta, jossa on graafinen käyttöliittymä sovelluksen toimintojen käyttämiseen. Se on asennettavissa myös Linux-koneisiin. Monimutkaisempien sovellusten luomisessa käytetään usein **Docker Compose**-työkalua, jonka avulla useampia kontteja voidaan hallita ja ohjata samalla kertaa, esim. node-sovellusta ja sen PostgreSQL-tietokantaa.

## Virtualisointi
Jotta virtualisointia voidaan käyttää, sen tuki on oltava päällä fyysisen koneen **UEFI**- tai **BIOS**-asetuksissa. Asetus löytyy helpoiten tekemällä kysely hakukoneella tietokoneen mallitietojen ja hakusanan BIOS tai UEFI avulla.

## Asentaminen Windows-koneeseen
Windows-alustalla asennus on järkevintä tehdä ottamalla käyttöön **Windows Subsystem for Linux version 2** eli **WSL2** ja asentamalla Docker Desktop-ohjelma virtualisoinnin hallintaa varten.

### WSL2:n käyttöönotto
Microsoftin ohje löytyy osoitteesta: https://learn.microsoft.com/en-us/windows/wsl/install-manual#step-2---check-requirements-for-running-wsl-2

Asennus edellyttää seuraavien komentojen suorittamista pääkäyttäjänä Powershell-istunnossa:

`dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`

Microsoftin ohjeen mukaisesti kone on käynnistettävä uudelleen komennon suorittamisen jälkeen. Seuraavaksi suoritetaan komento:

`dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`

Komennon suorittamisen jälkee ladataan ja asennetaan **WSL 2 Linux kernel**-päivitys. Latauslinkki on ohjesivulla.

Lopuksi asetetaan WSL 2 oletukseksi uusille Linux-jakeluille komennolla:
`wsl --set-default-version 2`

### Debian Linux asennus WSL2-alijärjestelmäksi

Käytettävissä olevat Linux-versiot voi selvittää pääkäyttäjänä PS-komennolla:
`wsl --list --online`

Komennon suorittaminen tulostaa listan käyttettävissä olevista jakaeluista:

```shell
NAME                                   FRIENDLY NAME
Ubuntu                                 Ubuntu
Debian                                 Debian GNU/Linux
kali-linux                             Kali Linux Rolling
Ubuntu-18.04                           Ubuntu 18.04 LTS
Ubuntu-20.04                           Ubuntu 20.04 LTS
Ubuntu-22.04                           Ubuntu 22.04 LTS
OracleLinux_7_9                        Oracle Linux 7.9
OracleLinux_8_7                        Oracle Linux 8.7
OracleLinux_9_1                        Oracle Linux 9.1
openSUSE-Leap-15.5                     openSUSE Leap 15.5
SUSE-Linux-Enterprise-Server-15-SP4    SUSE Linux Enterprise Server 15 SP4
SUSE-Linux-Enterprise-15-SP5           SUSE Linux Enterprise 15 SP5
openSUSE-Tumbleweed                    openSUSE Tumbleweed
```

Varsinainen asennus tehdää komennolla:
`wsl.exe --install -d Debian`, huomaa `.exe` komennon syntaksissa.

### Docker Desktop -ohjelman asennus
Sovelluksen voi asentaa lataamalla asennusohjelman joko Dockerin omilta sivuilta tai Microsoft Store:n kautta. Asennus on varsin suoraviivainen, tärkeää on valita WSL2, alustaksi Hyper-V:n asemesta. Yksityiskohtaiset asennusohjeet löytyvät [dockerdocs-sivulta](https://docs.docker.com/desktop/setup/install/windows-install/).

## Asentaminen Debian Linuxiin
Linux-alustalla Docker Desktop vaatii **KVM**-virtualisoinnin (Kernel Virtual Machine) tuen. Debian asentaa sen oletuksena. KVM:n toiminnan voi selvittää seuraavasti:

```shell
mikav@debian13:~$ lsmod | grep kvm
kvm_amd               217088  0
ccp                   163840  1 kvm_amd
kvm                  1396736  1 kvm_amd
irqbypass              12288  1 kvm
```

KVM-hakemiston omistajuus selvitetään komennolla `ls -al /dev/kvm`. Tarvittaessa annetaan nykyiselle käyttäjälle oikeudet `kvm`-ryhmään komennolla `sudo usermod -aG kvm $USER`.

## Gnome-työpöytä
Debian käyttää oletuksena **Gnome**-työpöytää, johon tarvitaan **KstatusNotifierItem**- ja **AppIndicator** -laajennukset. Asennus tehdään Selaimella Debian-koneesta käsin. Laajennus löytyy osoitteesta https://extensions.gnome.org/extension/615/appindicator-support/.

<img alt="image" src="https://github.com/user-attachments/assets/355f8037-3a7d-4d6a-89bc-e81826f643e4" />

Ennen laajennusten asentamista on asennettava **Gnome Shell -integraatio**, jonka jälkeen tarvittavat laajennukset voidaan asentaa. Asennuksen voi tarkistaa valisemalla sivun valikosta `Asennetut laajennukset`.

## Docker-asennus
Asennukseen tarvittavat paketit ladataan Docker:n virallisen dokumentaation skriptillä:

```shell
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
Varsinainen asennus suoritetaan komennolla
```shell
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Asennuksen jälkeen tarkistetaan, että palvelu on käynnissä komennolla `sudo systemctl status docker`.

Kokonaisuuden toiminnan voi tarkistaa komennolla `sudo docker run hello-world`.

### Docker Desktop
Asennus tehdään lataamalla `dep`-paketti selaimella osoitteesta https://desktop.docker.com/linux/main/amd64/docker-desktop-amd64.deb?utm_source=docker&utm_medium=webreferral&utm_campaign=docs-driven-download-linux-amd64

Tämän jälkeen tehdään päivitys komennolla `sudo apt-get update`.
Virallisessa ohjeessa asennus tehdään komennolla `sudo apt-get install ./docker-desktop-amd64.deb`, mutta se johtaa virheeseen `E: Unsupported file ./docker-desktop-amd64.deb given on commandline` . Paketin asennus onnistuu kuitenkin graafisen käyttöliittymän kautta valitsemalla tiedosto latauskansiosta ja käynnistämällä asennus hiiren 2-painikkeella.

## Asennus Mac-tietokoneeseen
Docker Desktop -sovelluksen voi asentaa sekä Intel-pohjaisiin että M-sarjan siruilla varustettuihin Applen tietokoneisiin. Asennusohjeet ja latauslinkit löytyvät Docker:n virallisesta [ohjeesta](https://docs.docker.com/desktop/setup/install/mac-install/).