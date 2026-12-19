[Посібник VAG Flash](https://github.com/dronchik123124/VAG-Flash/wiki) · [English](https://github.com/dronchik123124/VAG-Flash/wiki/EN-logos-mh2p-station-db) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/uk/logos/mh2p-station-db/)

## Встановлення бази логотипів радіостанцій на MH2p

<p>MIB2 High Plus</p>

> [!WARNING]
> Перевірте сумісність у розділі «Підготовка». Тут показано всі варіанти. Виконуйте лише кроки зі свого рецепта. Точні мітки носіїв і цільову версію звіряйте в застосунку. У каталозі немає позначки про перевірку цієї процедури.

### Кроки

**1. Підготовка**

<p>Для цього на магнітолі мають бути екрани GEM від Q3Team (форк ModKit) і зелене інженерне меню, для якого потрібні режим розробника та FEC 00000700 у 5F. Файл бази VW_STL_DB.sqlite має лежати в корені карти, логотипи в ньому - 320 на 240.</p>

<a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/README.md">github.com</a> · <a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/scripts/q3t_update_rsdb.sh">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Useful%20documents/Key%20combinations%20and%20shortcuts/index.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

**2. В авто**

<p>Коли магнітола працює, вставте карту й відкрийте зелене інженерне меню двома пальцями в нижньому правому куті екрана.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Useful%20documents/Key%20combinations%20and%20shortcuts/index.md">github.com</a>

**3. Меню**

<p>Відкрийте &quot;RSDB Q3Team&quot; і спершу запустіть &quot;Backup RSDB (radiostation logo database) to SD/USB&quot;. Поточна база скопіюється в папку backup на карті.</p>

<p><code>RSDB Q3Team › Backup RSDB (radiostation logo database) to SD/USB</code></p>

<a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/q3t_rsdb.esd">github.com</a> · <a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/scripts/q3t_backup_rsdb.sh">github.com</a>

**4. Меню**

<p>Запустіть &quot;Update Radiostation logo database (RSDB) from SD/USB&quot;. Скрипт скопіює VW_STL_DB.sqlite з карти на магнітолу.</p>

<p><code>RSDB Q3Team › Update Radiostation logo database (RSDB) from SD/USB</code></p>

<a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/q3t_rsdb.esd">github.com</a> · <a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/scripts/q3t_update_rsdb.sh">github.com</a>

**5. В авто**

<p>Перезапустіть магнітолу, утримуючи регулятор гучності 10 секунд.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Useful%20documents/Key%20combinations%20and%20shortcuts/index.md">github.com</a>

### Якщо не вдалося

**1. Рішення**

<p>Щоб повернутися, скопіюйте файл із папки backup у корінь карти й знову запустіть пункт оновлення.</p>

<a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/scripts/q3t_backup_rsdb.sh">github.com</a> · <a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/scripts/q3t_update_rsdb.sh">github.com</a>

### Після оновлення

**1. В авто**

<p>Якщо логотипів немає, збережіть радіостанції ще раз, щоб логотипи підтягнулися з нової бази.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

### Джерела

<a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/README.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Useful%20documents/Key%20combinations%20and%20shortcuts/index.md">github.com</a>

Джерела перевірено · 2026-12-11

---

[Каталог інструкцій](https://github.com/dronchik123124/VAG-Flash/wiki/UK-Procedures)

<!-- Managed by Publish guides -->
