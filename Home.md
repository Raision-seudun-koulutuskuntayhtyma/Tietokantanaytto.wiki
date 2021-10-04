# Tietokantojen oppilaitosnäyttö

Näyttötehtävässä rakennetaan ja ylläpidetään relaatiotietokantaa. Näyttö dokumentoidaan luomalla GitHub-repostitorio. Näytön sisältö on seuraava:

1. Asenna tietokantapalvelin ja sen hallintajärjestelmä virtuaalikoneeseen. Käyttöjärjestelmän saat valita vapaasti. Tietokantana on PostgreSQL. Myös sen jakelun saat valita vapaasti. Perustele valintasi (käyttöjärjestelmä ja tietokannan jakelu) dokumentaatioon.
2. Luo palvelimelle uusi tietokanta `Tukitietokanta`-skriptin avulla.
3. Tee tietokannasta varmuuskopio ja tallenna se repositorioon.
4. Luo seuraavat roolit tietokantaan

| Nimi | Tyyppi | 
|---|---|
Admins | Ryhmä
DBUsers | Ryhmä
CKeckelberg | Käyttäjä
AKalma | Käyttäjä

Liitä  CKeckelberg Admins-ryhmään ja AKalma DBUsers-ryhmään. Anna pääkäyttöoikeudet Admins-roolille koko tietokantaan.

5. Luo indeksi `henkilokunta`-taulun `sukunimi`-sarakkeeseen
6. Selvitä, mikä vaikutus indeksillä on taulusta `sukunimi`-sarakkeen perusteella tehtyihin kyselyihin. Dokumentoi testitulokset ilman indeksiä ja indeksin kanssa.  kerro myös, millä tavalla testasit indeksin toiminnan.

