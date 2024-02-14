# Rajapintapalvelu

Energiatodistusrekisterin rajapintapalvelun kautta voit hakea yksittäisen energiatodistuksen tiedot Suomi.fi-palveluväylästä joko pdf-tiedostona tai rakenteellisena tietona.

Lue lisää liittymisestä [energiatodistusrekisterin sivuilta](https://kehitys.energiatodistusrekisteri.fi/energiatodistusrekisterin-rajapintapalvelu).

## Tekniset ohjeet
Rajapintapalvelu käyttää X-ROADin REST-rajapintaa. Rajapinnan käytöstä on yleinen kuvaus [palveluväylän dokumentaatiossa](https://palveluhallinta.suomi.fi/fi/tuki/artikkelit/592bf54a03f6d100018db5d4) otsikon "2. X-Road-viestiprotokolla RESTille" alta.

### Rajapintakuvauksen hakeminen
Palveluväylän kautta voi hakea ETP:n rajapintapalvelun OpenAPI 3.1-muotoisen rajapintakuvauksen.
Esimerkkikutsu curl-ohjelmalla rajapintakuvauksen lataamiseksi testiympäristössä:
```sh
curl "https://oma-liityntäpalvelin/r1/FI-TEST/GOV/0948320-5/energiatodistusrekisteri-ara-svc/palveluvayla/openapi.json" -H "X-Road-Client: FI-TEST/CLASS/MEMBER/SUBSYSTEM"
```
Korvaa `oma-liityntäpalvelin` oman palvelimesi osoitteella `CLASS`, `MEMBER` ja `SUBSYSTEM` oman organisaatiosi tiedoilla. Lisäksi voit tarvita avaimen ja varmenteen autentikoituaksesi organisaatiosi liityntäpalvelimelle. Lisää komentoon `-E cert.pem --key key.pem`, sekä `-k` jotta `curl` ohittaa organisaatiosi liityntäpalvelimen varmenteiden tarkistamisen.

Kuvauksen voi renederöidä esimerkiksi [swagger.io:n editorin uudella versiolla](https://editor-next.swagger.io/)

### Rajapinnan käyttö
Rajapinnan kautta voi hakea energiatodistuksia JSON-muodossa tai pdf:nä. JSON-muotoisia todistuksia voi hakea versioituina (polussa 2013, tai 2018) tai vain yleistiedot (polussa any).

Esimerkkejä rajapinnan käytöstä:
```sh
# Hae yleistiedot todistuksista rakennustunnuksella. Korvaa `rakennustunnus` halutulla tunnuksella.
curl "https://oma-liityntäpalvelin/r1/FI-TEST/GOV/0948320-5/energiatodistusrekisteri-ara-svc/palveluvayla/v1/energiatodistukset/json/any?rakennustunnus=rakennustunnus" -H "X-Road-Client: FI-TEST/CLASS/MEMBER/SUBSYSTEM"

# Hae todistuksesta 2018-versio. Korvaa `id` todistuksen tunnuksella.
curl "https://oma-liityntäpalvelin/r1/FI-TEST/GOV/0948320-5/energiatodistusrekisteri-ara-svc/palveluvayla/v1/energiatodistukset/json/2018/id" -H "X-Road-Client: FI-TEST/CLASS/MEMBER/SUBSYSTEM"

# Hae todistuksesta ruotsinkielinen pdf jos se on saatavilla ja muutoin suomenkielinen versio.
curl "https://oma-liityntäpalvelin/r1/FI-TEST/GOV/0948320-5/energiatodistusrekisteri-ara-svc/palveluvayla/v1/energiatodistukset/pdf/id" -H "X-Road-Client: FI-TEST/CLASS/MEMBER/SUBSYSTEM" -H "Accept-language: sv,fi;q=0.5" > todistus.pdf
```