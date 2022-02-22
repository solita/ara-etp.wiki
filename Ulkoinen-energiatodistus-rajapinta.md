# Johdanto

Energiatodistusrekisterissä on laskentaohjelmistoja varten ulkoinen rajapinta, josta voi lähettää uuden energiatodistuksen (luonnos) järjestelmään.

Rajapinnan testaus ja kokeilu pitää ensisijaisesti tehdä testiympäristössä: https://private.testi.energiatodistusrekisteri.fi/. Laskentaohjelmiston valmistaja voi pyytää ARA:lta yleisen testitunnuksen testiympäristöön.

# Rajapinta

Rajapinta on versiokohtainen ja löytyy poluista:
- /api/external/energiatodistukset/2013
- /api/external/energiatodistukset/2018

Rajapinta on käytettävissä ympäristöissä:
- Testi: https://private.testi.energiatodistusrekisteri.fi (kehitys ja testaus)
- Tuotanto: https://private.energiatodistusrekisteri.fi (vain tuotantokäyttö)

Energiatodistus lähetetään rajapintaan [https/post](https://en.wikipedia.org/wiki/POST_(HTTP))-pyyntönä ja energiatodistuksen tiedot on json-muodossa (utf-8).

Käyttäjätunnistus perustuu [http/basic](https://en.wikipedia.org/wiki/Basic_access_authentication)-menetelmään. Käyttäjätunnus on laatijan sähköpostiosoite ja salasana laatijan määrittämä tiedonsiirron salasana. Nämä tiedot löytyvät laatijan omista tiedoista. 

Jokaisella energiatodistusversiolla on oma tietosisältö:
- 2013:
- [2018](https://github.com/solita/etp-core/wiki/Energiatodistus-2018) 

# Virheet

# Varoitukset