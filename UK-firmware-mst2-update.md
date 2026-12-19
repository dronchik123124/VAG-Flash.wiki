[Посібник VAG Flash](https://github.com/dronchik123124/VAG-Flash/wiki) · [English](https://github.com/dronchik123124/VAG-Flash/wiki/EN-firmware-mst2-update) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/uk/firmware/mst2-update/)

## Оновлення прошивки MIB2 Standard

<p>MIB2 Standard</p>

> [!WARNING]
> Перевірте сумісність у розділі «Підготовка». Тут показано всі варіанти. Виконуйте лише кроки зі свого рецепта. Точні мітки носіїв і цільову версію звіряйте в застосунку. У каталозі немає позначки про перевірку цієї процедури.

### Кроки

**1. Підготовка**

<p>Підключіть до автомобіля зарядний пристрій для акумулятора і не заводьте двигун під час оновлення.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Kessy%20%26%20Updates/index.md">github.com</a>

**2. Підготовка**

<p>Використайте окрему SD FAT32 з файлами оновлення в корені. Вийміть інші SD та вставте <strong>‹прошивка›</strong> у SD1. Збережіть оригінальну карту навігації.</p>

<a href="https://www.clubseatleon.net/viewtopic.php?f=9&amp;start=3045&amp;t=118140">www.clubseatleon.net</a> · <a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**3. Меню**

<p>Для стандартного оновлення утримуйте MENU близько 3 секунд. У меню оновлення виберіть SD. Перед натисканням Start і Next переконайтеся, що цільова версія відповідає <strong>‹цільовій версії в рецепті›</strong>. Якщо вона відрізняється, зупиніться.</p>

<p><code>MENU › Software update/versions › Update › SD card</code></p>

<a href="https://www.clubseatleon.net/viewtopic.php?f=9&amp;start=3045&amp;t=118140">www.clubseatleon.net</a> · <a href="https://www.youtube.com/watch?v=6FlHM9VZl_s">www.youtube.com</a>

**4. Меню**

<p><strong>Лише для</strong> · Режим експерта</p>

<p>Лише як альтернативу для вже встановленого тулбокса olli991 з доступним Testmode використайте ручний SWDL. Виберіть усі модулі й перегляньте їх перед встановленням. Пропустіть цей варіант, якщо обрали Standard.</p>

<p><code>Testmode › SWDL › Software Download Manual Download › Start Download › Select all</code></p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**5. Попередження**

<p><strong>Лише для</strong> · Режим експерта</p>

<p>Щоб зберегти тулбокс, відкрийте cpu або cpuplus і зніміть позначку з модуля esd_sec. Якщо його залишити, оновлення видалить тулбокс.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**6. Очікування**

<p>Дочекайтеся перезапусків магнітоли. Під час встановлення не виймайте карту та не вимикайте живлення.</p>

<a href="https://www.clubseatleon.net/viewtopic.php?f=9&amp;start=3045&amp;t=118140">www.clubseatleon.net</a>

**7. Перевірка**

<p>Після завершення перевірте встановлений трейн і MU. Збережіть їх у Гаражі перед плануванням наступного оновлення.</p>

<a href="https://vagupdate.com/faqs">vagupdate.com</a>

### Якщо не вдалося

[Якщо оновлення MIB2 Standard не вдалося](https://github.com/dronchik123124/VAG-Flash/wiki/UK-recovery-mst2)

**1. Рішення**

<p>Якщо магнітола не читає карту, підготуйте її ще раз на іншій карті. Неякісні та підроблені SD-карти - найчастіша причина збоїв.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Bench%20Setup%20%26%20Tools/SD%20card%20testing/index.md">github.com</a>

**2. Попередження**

<p>Якщо після оновлення прошивки магнітола постійно перезапускається, кодування може вибирати скін, якого немає в новій прошивці. Зверніться по допомогу, перш ніж змінювати кодування.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MST2%20TechniSat%20Preh/02xx%20to%2004xx%20firmware%20update/index.md">github.com</a>

**3. Рішення**

<p>Зміни, зроблені тулбоксом, можна скасувати його функціями відновлення, які використовують папку backup/ на карті тулбокса.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**4. Попередження**

<p>Магнітолі, яка зовсім не запускається, потрібне аварійне завантаження через послідовний адаптер із розкриттям корпусу. Це робота на стенді; зверніться по допомогу до спільноти тулбокса.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MST2%20TechniSat%20Preh/MIB%20STD2%20Network%20and%20Logging/Recovery%20via%20Emergency%20Download/index.md">github.com</a>

### Після оновлення

[Після оновлення MIB2 Standard](https://github.com/dronchik123124/VAG-Flash/wiki/UK-after-update-mst2)

**1. Меню**

<p>Якщо блок 5F показує помилку 1556, відкрийте тулбокс у зеленому інженерному меню, запустіть &quot;Clean SWDL history and keep only non-duplicated FW updates&quot;, перезапустіть магнітолу й видаліть помилку.</p>

<p><code>Tools › Clean SWDL history and keep only non-duplicated FW updates</code></p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**2. Перевірка**

<p>Відкрийте зелене інженерне меню. Якщо пункту тулбокса немає, його видалило оновлення прошивки; встановіть тулбокс ще раз.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**3. В авто**

<p>Якщо логотипи радіостанцій зникли, натисніть і утримуйте кожну збережену станцію, щоб зберегти її знову; логотип тоді підтягнеться з бази.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

### Джерела

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a> · <a href="https://www.clubseatleon.net/viewtopic.php?f=9&amp;start=3045&amp;t=118140">www.clubseatleon.net</a> · <a href="https://www.youtube.com/watch?v=6FlHM9VZl_s">www.youtube.com</a>

Джерела перевірено · 2026-12-16

---

[Каталог інструкцій](https://github.com/dronchik123124/VAG-Flash/wiki/UK-Procedures)

<!-- Managed by Publish guides -->
