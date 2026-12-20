# MadalHind OSM export (Эстония)

Eesti kaupluste iganädalane väljavõte OpenStreetMapist [MadalHind.ee poekaardi](https://madalhind.ee/kauplused/) jaoks:
toidu- ja alkoholipoed, kaubanduskeskused, apteegid, muud kauplused, maamärgid ja taaraautomaadid. Failid on GitHub Pagesis
Overpass API vastuse vormingus, kirjeldus: https://aeronavtik.github.io/madalhind-osm/. Andmed © OpenStreetMapi kaastöölised, ODbL.
[MadalHind.ee](https://madalhind.ee/) koondab Eesti poekettide kliendilehed ühte kohta.

Еженедельная выгрузка из OpenStreetMap для [карты магазинов](https://madalhind.ee/kauplused/) сайта MadalHind.ee: продуктовые и алкогольные магазины,
торговые центры, аптеки и промтовары, ориентиры (станции, автовокзалы, рынки, управы, больницы, почта, церкви, музеи)
и автоматы приёма тары (taaraautomaadid) — только Эстония, обрезка по официальной границе.

Особенности Эстонии: граница по `ISO3166-1=EE`, тег `name:et`, сети: `shop=alcohol` в продуктах (CityAlko,
A1000 Market), электроника (Euronics), спорт (Sportland), стройматериалы; автоматы тары — `vending=bottle_return` и автоматы /
пункты приёма с «taara» или «pandi» в названии.

Зачем: без выгрузки сайт берёт данные OSM из общих серверов Overpass, а они часто перегружены (22.11.2026 днём
overpass-api.de отвечал 502, maps.mail.ru — 504, private.coffee не отвечал). Тогда на карту не попадают сети без своего
источника (Grossi, Meie Toidukaubad, Südameapteek, Euroapteek, Bauhof, K-Rauta, JYSK и др.), торговые центры,
тароматы и ориентиры.

Раз в неделю (суббота, запасной запуск — вторник) GitHub Actions:

1. скачивает свежую выгрузку Эстонии с [Geofabrik](https://download.geofabrik.de/europe/estonia.html) (~125 МБ);
2. вырезает Эстонию по границе и оставляет нужные объекты утилитой [osmium](https://osmcode.org/osmium-tool/);
3. `build.php` пишет файлы в формате ответа Overpass API (`food.json`, `other.json`, `places.json`, `meta.json`);
4. публикует их на GitHub Pages вместе с эстонской страницей `index.html` (описание выгрузки, 20.12.2026).

Если объектов подозрительно мало (food < 500 или other < 200), выгрузка не публикуется, и на Pages остаются прежние файлы.

## Сайт

Сайт ищет выгрузку сам, по адресу https://aeronavtik.github.io/madalhind-osm/meta.json (`OsmData::exportUrl`, настройка `stores.osm_export` его меняет). Пока адрес
не отвечает (или meta.json старше 12 суток), импорт идёт через Overpass раз в неделю; когда выгрузка появится — сайт
загружает каждый новый выпуск, раз в неделю (`mz:stores-import`, 03:15 по Таллину).

Версии actions с 21.11.2026 (checkout v7, configure-pages v6, upload-pages-artifact v5,
deploy-pages v5): со старыми deploy-pages не находил артефакт.
