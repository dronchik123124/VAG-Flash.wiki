[Посібник VAG Flash](https://github.com/dronchik123124/VAG-Flash/wiki) · [English](https://github.com/dronchik123124/VAG-Flash/wiki/EN-logos-mhi2-station-db) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/uk/logos/mhi2-station-db/)

## Встановлення бази логотипів радіостанцій на MIB2 High

<p>MIB2 High</p>

> [!WARNING]
> Перевірте сумісність у розділі «Підготовка». Тут показано всі варіанти. Виконуйте лише кроки зі свого рецепта. Точні мітки носіїв і цільову версію звіряйте в застосунку. У каталозі немає позначки про перевірку цієї процедури.

### Кроки

**1. Підготовка**

<p>Файл бази VW_STL_DB.sqlite має лежати в папці Radiostations на картці з тулбоксом MIB2 High. VAG Flash записує його туди. Тулбокс уже має бути встановлений на магнітолі.</p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/Toolbox/scripts/install_rsdb.sh">github.com</a>

**2. Попередження**

<p>Для MHI2Q та магнітол, перероблених із CN, RoW або US на EU, вікі MIB вказує версію бази логотипів 1.10.52, а не останню офіційну. Перевірте сторінку версій, перш ніж брати іншу базу.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

**3. В авто**

<p>Вставте картку, відкрийте зелене інженерне меню й запустіть тулбокс.</p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/README.md">github.com</a>

**4. Меню**

<p>Запустіть &quot;Install new Radio Station DB&quot;. Скрипт зберігає резервну копію поточної бази й копіює нову в /net/mmx/mnt/boardbook/RSDB/.</p>

<p><code>Various › Install new Radio Station DB</code></p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/Toolbox/scripts/install_rsdb.sh">github.com</a> · <a href="https://github.com/jilleb/mib2-toolbox/blob/master/Toolbox/GEM/mqb-various.esd">github.com</a>

**5. В авто**

<p>Коли скрипт повідомить про завершення, перезапустіть магнітолу.</p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/Toolbox/scripts/install_rsdb.sh">github.com</a>

### Якщо не вдалося

**1. Рішення**

<p>Тулбокс робить на картці резервну копію старої бази перед копіюванням нової. Зберігайте картку, доки не переконаєтеся, що логотипи працюють.</p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/Toolbox/scripts/install_rsdb.sh">github.com</a>

### Після оновлення

**1. В авто**

<p>Якщо логотипів немає, натисніть і утримуйте кожну збережену станцію, щоб вона зберіглася знову й логотип підтягнувся з бази.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

### Джерела

<a href="https://github.com/jilleb/mib2-toolbox">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

Джерела перевірено · 2026-12-07

---

[Каталог інструкцій](https://github.com/dronchik123124/VAG-Flash/wiki/UK-Procedures)

<!-- Managed by Publish guides -->
