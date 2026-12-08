# Cameroon — OpenStreetMap places and cities

The named places and the cities of **Cameroon** (CM), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 63,091 places in 5 part(s) of this repository
- 13,555 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **50 cities**, **349 towns** and 13,156 smaller settlements, 13,555 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Abong-Mbang | city | 3.9884 | 13.1717 |
| Akonolinga | city | 3.7734 | 12.2449 |
| Ambam | city | 2.3851 | 11.2669 |
| Bafang | city | 5.1587 | 10.1798 |
| Bafia | city | 4.7399 | 11.2206 |
| Bafoussam | city | 5.4759 | 10.4218 |
| Bamenda | city | 5.9614 | 10.1517 |
| Bamenda | city | 9.4452 | 13.5472 |
| Bangangté | city | 5.1396 | 10.5235 |
| Banyo | city | 6.7485 | 11.8046 |
| Batouri | city | 4.4356 | 14.3648 |
| Bertoua | city | 4.5776 | 13.6844 |
| Buea | city | 4.1568 | 9.2316 |
| Douala | city | 4.0429 | 9.7062 |
| Dschang | city | 5.4470 | 10.0533 |
| Ebolowa | city | 2.9194 | 11.1517 |
| Edéa | city | 3.7990 | 10.1266 |
| Foumban | city | 5.7282 | 10.8972 |
| Garoua | city | 9.3071 | 13.3934 |
| Guider | city | 9.9302 | 13.9468 |
| Kaélé | city | 10.1096 | 14.4461 |
| Kousséri | city | 12.0831 | 15.0191 |
| Kribi | city | 2.9434 | 9.9127 |
| Kumba | city | 4.6378 | 9.4409 |
| Kumbo | city | 6.2109 | 10.6868 |
| Limbé | city | 4.0103 | 9.2071 |
| Lomié | city | 3.1598 | 13.6183 |
| Maroua | city | 10.6033 | 14.3282 |
| Mbalmayo | city | 3.5152 | 11.5031 |
| Mbouda | city | 5.6274 | 10.2547 |
| Meiganga | city | 6.5172 | 14.2948 |
| Mfou | city | 3.7159 | 11.6432 |
| Mokolo | city | 10.7410 | 13.7987 |
| Moloundou | city | 2.0436 | 15.2166 |
| Monatélé | city | 4.2589 | 11.2044 |
| Mora | city | 11.0485 | 14.1343 |
| Ngaoundéré | city | 7.3212 | 13.5878 |
| Nkongsamba | city | 4.9525 | 9.9392 |
| Ntui | city | 4.4459 | 11.6281 |
| Poli | city | 8.4764 | 13.2424 |
| Sangmélima | city | 2.9362 | 11.9756 |
| Tcholliré | city | 8.4033 | 14.1675 |
| Three Corners Bekondo | city | 4.6604 | 9.3203 |
| Tibati | city | 6.4659 | 12.6251 |
| Tignère | city | 7.3732 | 12.6529 |
| Yabassi | city | 4.4604 | 9.9709 |
| Yagoua | city | 10.3444 | 15.2266 |
| Yaoundé | city | 3.8690 | 11.5213 |
| Yokadouma | city | 3.5153 | 15.0510 |
| Éséka | city | 3.6413 | 10.7742 |
| Afanloum | town | 4.0906 | 12.0367 |
| Akom II | town | 2.8133 | 10.5443 |
| Akono | town | 3.5015 | 11.3282 |
| Akoéman | town | 3.1917 | 11.5734 |
| Akwaya | town | 6.3789 | 9.5103 |
| Angossas | town | 4.0763 | 12.9886 |
| Assighassia | town | 11.1357 | 13.8830 |
| Assié | town | 3.3441 | 11.3033 |
| Atok | town | 4.0076 | 12.7792 |
| Awaé | town | 3.8996 | 11.8834 |

The other 339 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
