# Johdanto

Energiatodistusrekisterissä on laskentaohjelmistoja varten ulkoinen rajapinta, josta voi lähettää uuden energiatodistuksen (luonnos) järjestelmään.

Rajapinnan testaus ja kokeilu pitää ensisijaisesti tehdä testiympäristössä: https://private.testi.energiatodistusrekisteri.fi/. Laskentaohjelmiston valmistaja voi pyytää ARA:lta testitunnuksen testiympäristöön.

# Rajapinta

Rajapinta on versiokohtainen ja löytyy poluista:
- /api/external/energiatodistukset/2013
- /api/external/energiatodistukset/2018

Rajapinta on käytettävissä ympäristöissä:
- Testi: https://private.testi.energiatodistusrekisteri.fi (kehitys ja testaus)
- Tuotanto: https://private.energiatodistusrekisteri.fi

Tunnistusmenetelmä (autentikaatio) on [http/basic](https://en.wikipedia.org/wiki/Basic_access_authentication). Käyttäjätunnus on laatijan sähköpostiosoite ja salasana laatijan määrittämä tiedonsiirron salasana. Nämä tiedot löytyvät laatijan omista tiedoista. 

Jokaisella energiatodistusversiolla on oma tietosisältö:
