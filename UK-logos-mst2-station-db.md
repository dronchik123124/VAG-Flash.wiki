[Посібник VAG Flash](https://github.com/dronchik123124/VAG-Flash/wiki) · [English](https://github.com/dronchik123124/VAG-Flash/wiki/EN-logos-mst2-station-db) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/uk/logos/mst2-station-db/)

## Встановлення бази логотипів радіостанцій на MIB2 Standard

<p>MIB2 Standard</p>

> [!WARNING]
> Перевірте сумісність у розділі «Підготовка». Тут показано всі варіанти. Виконуйте лише кроки зі свого рецепта. Точні мітки носіїв і цільову версію звіряйте в застосунку. У каталозі немає позначки про перевірку цієї процедури.

### Кроки

**1. Підготовка**

<p>Файл бази VW_STL_DB.sqlite (або stl.1vw) має лежати в папці custom/stationdb на картці з тулбоксом olli991. VAG Flash записує його туди. Тулбокс уже має бути встановлений на магнітолі.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/cpu/onlineservices/1/default/tsd/etc/persistence/esd/scripts/copy_stationdb.sh">github.com</a>

**2. Попередження**

<p>Для магнітоли, переробленої з CN, RoW або US на EU, вікі MIB вказує версію бази логотипів 1.10.52, а не останню офіційну. Перевірте сторінку версій, перш ніж брати іншу базу.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

**3. В авто**

<p>Вставте картку, відкрийте зелене інженерне меню й запустіть тулбокс.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**4. Меню**

<p>Запустіть &quot;Copy radio station logo DB to unit&quot;. Скрипт зберігає на картці резервну копію поточної бази, копіює нову в /tsd/etc/stationdb/ і видаляє кеш логотипів.</p>

<p><code>customization › advanced › Copy radio station logo DB to unit</code></p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/cpu/onlineservices/1/default/tsd/etc/persistence/esd/scripts/copy_stationdb.sh">github.com</a> · <a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/toolbox/gem/cpu/onlineservices/1/default/tsd/etc/persistence/esd/mibstd2-advanced.esd">github.com</a>

**5. В авто**

<p>Коли скрипт повідомить про завершення, перезапустіть магнітолу.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/cpu/onlineservices/1/default/tsd/etc/persistence/esd/scripts/copy_stationdb.sh">github.com</a>

### Якщо не вдалося

**1. Рішення**

<p>Якщо скрипт повідомляє, що файл бази не знайдено, перевірте, що файл називається VW_STL_DB.sqlite або stl.1vw і лежить у custom/stationdb на картці, де є папка toolbox.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/cpu/onlineservices/1/default/tsd/etc/persistence/esd/scripts/copy_stationdb.sh">github.com</a>

**2. Меню**

<p>Щоб повернути попередню базу, запустіть &quot;Restore radio station logo DB from backup&quot;.</p>

<p><code>customization › advanced › Restore radio station logo DB from backup</code></p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/toolbox/gem/cpu/onlineservices/1/default/tsd/etc/persistence/esd/mibstd2-advanced.esd">github.com</a>

### Після оновлення

**1. В авто**

<p>Якщо логотипів немає, натисніть і утримуйте кожну збережену станцію, щоб вона зберіглася знову й логотип підтягнувся з бази.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

### Джерела

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

Джерела перевірено · 2026-12-07

---

[Каталог інструкцій](https://github.com/dronchik123124/VAG-Flash/wiki/UK-Procedures)

<!-- Managed by Publish guides -->
