ARA [Energiatodistusrekisterin](https://energiatodistusrekisteri.fi/) aineistopalvelu tarjoaa rajapinnan energiatodistusten tietojen hakemiseen koneluettavassa muodossa.


# Aineiston lataaminen
Aineistojen käyttämiseen tarvitaan Asumisen rahoitus- ja kehittämiskeskuksen (ARA) myöntämä rajapinta-avain ja rajapinnan URL. Alla olevassa esimerkissä:
- rajapinta-avain: `eWh0ZXlzaGVua2lsb0BvcmdhbmlzYWF0aW8uZmk6YWh5MFhhaXRoYTFwbzdpdmFlM3Rob28zbWFpR2FpOE9vRGllOGhlaTdyYWhwaGV1cDU=`
- URL: `https://example.energiatodistusrekisteri.fi/api/external/aineisto/1/energiatodistukset.csv`

Aineisto haetaan kahdessa vaiheessa. Ensiksi tehdään HTTPS GET -pyyntö ARAn toimittamaan URL-osoitteeseen, jossa on Authorization -headeriin merkitty arvoksi "Basic ${API_KEY}", eli esimerkin tapauksessa:

    Basic eWh0ZXlzaGVua2lsb0BvcmdhbmlzYWF0aW8uZmk6YWh5MFhhaXRoYTFwbzdpdmFlM3Rob28zbWFpR2FpOE9vRGllOGhlaTdyYWhwaGV1cDU=

Jos API key on oikein ja voimassa, saadaan vastauksena HTTP 302 -statuksella varustettu redirect -viesti.

Tämän `location`-header sisältää allekirjoitetun URL:n, jonka kautta aineiston saa ladattua. Lataus tulisi aloittaa välittömästi, koska allekirjoitus on voimassa noin minuutin.

Jos HTTP-asiakasohjelma seuraa HTTP 302 –uudelleenohjauksia automaattisesti, ei aineistopalveluun liittyjän välttämättä tarvitse tehdä muuta aineiston lataamiseksi.

Jos HTTP-asiakasohjelma ei automaattisesti seuraa HTTP 302 -uudelleenohjausta, palveluun liittyjän tulee toteuttaa se niin, että lataus aloitetaan allekirjoituksen voimassaoloajan sisällä.

Esimerkin tapauksessa `curl` -työkalulla lataaminen tehtäisiin komennolla

```bash
curl –L \
    -H "Authorization: Basic eWh0ZXlzaGVua2lsb0BvcmdhbmlzYWF0aW8uZmk6YWh5MFhhaXRoYTFwbzdpdmFlM3Rob28zbWFpR2FpOE9vRGllOGhlaTdyYWhwaGV1cDU=" \
    https://example.energiatodistusrekisteri.fi/api/external/aineisto/1/energiatodistukset.csv
```

# Aineiston tulkinta
Palvelun tuottama aineisto on CSV-muodossa niin, että kutakin energiatodistusta vastaa yksi rivi. Rivien sarakejoukko riippuu
ladatun aineiston tyypistä, ja ne on kuvattu alla olevissa dokumenteissa.

- [suppea-henkilotietoja-sisaltava-aineisto.docx](https://github.com/solita/etp-core/files/10580074/suppea-henkilotietoja-sisaltava-aineisto.docx)
- [laaja-ei-henkilotietoja-sisaltava-aineisto.docx](https://github.com/solita/etp-core/files/10580073/laaja-ei-henkilotietoja-sisaltava-aineisto.docx)
- [laaja-henkilotietoja-sisaltava-aineisto.docx](https://github.com/solita/etp-core/files/10580076/laaja-henkilotietoja-sisaltava-aineisto.docx)
- [kenttien-valikot.xlsx](https://github.com/solita/etp-core/files/10580075/kenttien-valikot.xlsx)

Lisäksi numeerisena id:na tuotettujen sarakkeiden selitteet löytyvät [Luokittelut](Aineistopalvelu-Luokittelut) -sivulta.