# Valmiiden kuvien muokaaminen
Useimmat kuvat on tehty amerikkalaisin asetuksin, jolloin kontista saattaa puuttua asetuksia, joita suomalaisessa järjestelmässä tarvittaisiin. Levykuvat ovat minimalistisia ja niistä saattaa puutua mm. tekstieditori. Eräänä mahdollisuutena on käyttää kopiointikomentoa ja kopioida tiedosto kontista tietokoneelle ja muokata sitä tietokoneen editorilla. Muokkauksen jälkeen voi palauttaa tiedoston takaisin uudella kopiointikomennolla. Editori saattaa kuitenkin olla tarpeellinen erilaisten konfiguraatiotiedostojen muokkaamisessa ja silloin on perusteltua asentaa jokin editori kontin käyttörjestelmään. Seuraavassa esimerkissä lisätään `nano`-editori `postgresql:trixie-lts`-konttiin. Käyttämällä Portainer-sovelluksen `Console`-toimintoa:

```shell
apt-get update
apt-get install nano
```

Nano-editorin asennuksen jälkeen voidaan muokataan `/etc`-hakemistossa olevaa `locale.gen`tiedostoa, jotta saataisiin suomalaiset aakkostukset käyttöön:

```shell
cd /etc
nano locale.gen
```
Tiedostossa on eri maiden maa-asetuksia. Niiden joukosta etstitään `fi_FI.UTF-8`-asetus ja poistetaan siitä kommenttimerkki `#` ja tallennetaan tiedosto `CTRL` + `o` -komennolla. Editorin saa suljettua komennolla `CTRL` + `x`.
