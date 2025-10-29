# Docker-sovellus
**Docker** kontainerisointi- ja ajoympäristö, joka mahdollistaa sovelluksen joustavan virtulisoinnin. Sovellusta varten luodaan Docker-ohjelmiston avulla Linux-ympäristö, johon asennetaan tarvittavat ohjelmointityökalut ja palvelut. Sovelluskehittäjä luo ohjelmakoodista ja sen riippuvuuksista, kuten kirjastoista ja moduuleista Docker **image**:n. Useimmista ohjelmointiympäristöistä on olemassa valmiit imaget, jotka sovelluskehittäjä voi ladata valmiiksi konfiguroituina paketteina **Docker Hub**-palvelusta. Testausta ja tuotantoa varten imagesta luodaan kontti, jolla sovellusta ajetaan. Linux-ymäristöissä Docker toimii usein komentoriviltä. Windows- ja Mac-ympäritöissä käytetään pääasiassa **Docker Desktop**-sovellusta, jossa on graafinen käyttöliittymä sovelluksen toimintojen käyttämiseen. Se on asennettavissa myös Linux-koneisiin.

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

### Debian Linux asennus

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

## Asentaminen Debian Linuxiin
