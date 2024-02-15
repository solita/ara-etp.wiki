# Rajapintapalvelu

Energiatodistusrekisterin rajapintapalvelun kautta voit hakea energiatodistusten tietoja Suomi.fi-palveluväylästä joko PDF-tiedostona tai rakenteellisena tietona (JSON).

Lue lisää liittymisestä [energiatodistusrekisterin sivuilta](https://testi.energiatodistusrekisteri.fi/energiatodistusrekisterin-rajapintapalvelu).

## Tekniset ohjeet
Rajapintapalvelu käyttää X-ROADin REST-rajapintaa. Rajapinnan käytöstä on yleinen kuvaus [palveluväylän dokumentaatiossa](https://palveluhallinta.suomi.fi/fi/tuki/artikkelit/592bf54a03f6d100018db5d4) otsikon "2. X-Road-viestiprotokolla RESTille" alta.

### Rajapintakuvauksen hakeminen
Palveluväylään liittymisen jälkeen voit hakea ETP:n rajapintapalvelun OpenAPI 3.1-muotoisen rajapintakuvauksen.
Esimerkkikutsu curl-ohjelmalla rajapintakuvauksen lataamiseksi testiympäristössä:
```sh
curl "https://oma-liityntäpalvelin/r1/FI-TEST/GOV/0948320-5/energiatodistusrekisteri-ara-svc/palveluvayla/openapi.json" -H "X-Road-Client: FI-TEST/CLASS/MEMBER/SUBSYSTEM"
```
Korvaa `oma-liityntäpalvelin` oman palvelimesi osoitteella `CLASS`, `MEMBER` ja `SUBSYSTEM` oman organisaatiosi tiedoilla. Lisäksi voit tarvita avaimen ja varmenteen autentikoituaksesi organisaatiosi liityntäpalvelimelle. Lisää komentoon `-E cert.pem --key key.pem`, sekä `-k` jotta `curl` ohittaa organisaatiosi liityntäpalvelimen varmenteiden tarkistamisen.

Kuvauksen voi renederöidä esimerkiksi [swagger.io:n editorin uudella versiolla](https://editor-next.swagger.io/)

### Rajapinnan käyttö
Rajapinnan kautta voi hakea energiatodistuksia JSON-muodossa tai PDF:nä. JSON-muotoisia todistuksia voi hakea versioituina (polussa 2013, tai 2018) tai vain yleistiedot (polussa any). PDF:iä voi hakea ainoastaan todistuksen tunnuksen perusteella.

#### Esimerkkejä rajapinnan käytöstä:
Tiedät vain rakennustunnuksen ja haluat saada uusimman energiatodistuksen rakennukselle. Hae yleistiedot todistuksista rakennustunnuksella. Korvaa `tunnus` halutulla rakennustunnuksella.
```sh
curl "https://oma-liityntäpalvelin/r1/FI-TEST/GOV/0948320-5/energiatodistusrekisteri-ara-svc/palveluvayla/v1/energiatodistukset/json/any?rakennustunnus=tunnus" -H "X-Road-Client: FI-TEST/CLASS/MEMBER/SUBSYSTEM"
```

Rajapinta palauttaa perustiedot kaikista rakennukselle tehdyistä todistuksista. Uusimman todistuksen voi päätellä `allekirjoitusaika`-kentästä, tai `korvaava-energiatodistus-id`-kenttiä tutkimalla. 

Tiedoista voidaan nähdä versio-kentästä esimerkiksi että rakennukselle on saatavilla vuoden 2018 muotoinen energiatodistus. Energiatodistustunnuksella (`id`-kenttä) voidaan hakea todistuksen tiedot json-muodossa. Korvaa `id` polussa todistuksen tunnuksella.
```sh
curl "https://oma-liityntäpalvelin/r1/FI-TEST/GOV/0948320-5/energiatodistusrekisteri-ara-svc/palveluvayla/v1/energiatodistukset/json/2018/id" -H "X-Road-Client: FI-TEST/CLASS/MEMBER/SUBSYSTEM"
```

Vaihtoehtoisesti voidaan hakea PDF todistuksesta todistuksen tunnuksen perusteella. Hae todistuksesta ruotsinkielinen PDF jos se on saatavilla ja muutoin suomenkielinen versio `--Accept-Language` otsikon mukaisesti.
```sh
curl "https://oma-liityntäpalvelin/r1/FI-TEST/GOV/0948320-5/energiatodistusrekisteri-ara-svc/palveluvayla/v1/energiatodistukset/pdf/id" -H "X-Road-Client: FI-TEST/CLASS/MEMBER/SUBSYSTEM" -H "Accept-language: sv,fi;q=0.5" > todistus.pdf
```