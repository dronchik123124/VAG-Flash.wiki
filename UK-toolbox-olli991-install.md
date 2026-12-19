[Посібник VAG Flash](https://github.com/dronchik123124/VAG-Flash/wiki) · [English](https://github.com/dronchik123124/VAG-Flash/wiki/EN-toolbox-olli991-install) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/uk/toolbox/olli991-install/)

## Встановлення MIB STD2 Toolbox

<p>MIB2 Standard</p>

> [!WARNING]
> Перевірте сумісність у розділі «Підготовка». Тут показано всі варіанти. Виконуйте лише кроки зі свого рецепта. Точні мітки носіїв і цільову версію звіряйте в застосунку. У каталозі немає позначки про перевірку цієї процедури.

### Спочатку виконайте · Увімкнення режиму розробника в блоці 5F

[Увімкнення режиму розробника в блоці 5F](https://github.com/dronchik123124/VAG-Flash/wiki/UK-developer-mode-5f)

**1. Підготовка**

<p>Підключіть діагностичний засіб (OBDeleven, VCDS або VCP) і відкрийте блок 5F (Information Electronics).</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MQB%20CODING/5F%20-%20Enabling%20Developer%20Mode%20and%20Hidden%20Menu/index.md">github.com</a>

**2. Рішення**

<p>Відкрийте сеанс розробки: OBDeleven: Change Service, Development mode. VCDS: Security Access з кодом S12345. VCP: Engineer mode, Security Access з кодом 20103.</p>

<p>Старі версії VCDS не приймають S12345.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MQB%20CODING/5F%20-%20Enabling%20Developer%20Mode%20and%20Hidden%20Menu/index.md">github.com</a> · <a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox">github.com</a>

**3. Меню**

<p>В адаптаціях знайдіть канал &quot;Developer mode&quot; і встановіть значення active.</p>

<p><code>Adaptation › Developer mode</code></p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MQB%20CODING/5F%20-%20Enabling%20Developer%20Mode%20and%20Hidden%20Menu/index.md">github.com</a> · <a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox">github.com</a>

**4. В авто**

<p>Перезапустіть магнітолу, утримуючи регулятор гучності приблизно 10 секунд.</p>

<p>У таблиці кнопок для SEAT MST2 натомість указано кнопку живлення.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Useful%20documents/Key%20combinations%20and%20shortcuts/index.md">github.com</a>

**5. Перевірка**

<p>Утримуйте MENU, щоб відкрити сервісне меню. Тепер у ньому є додатковий пункт &quot;Testmode&quot;.</p>

<p><code>Testmode</code></p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox">github.com</a>

### Кроки

**1. Попередження**

<p>Магнітоли 5C0035684F, 5F003587* і 5QA035874*, магнітоли SEAT із прошивкою 05xx і Volkswagen із прошивкою вище 06xx не можуть встановити тулбокс з SD-карти. Їм потрібен спосіб через USB, eMMC або консоль із документації тулбокса.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a> · <a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox">github.com</a>

**2. Попередження**

<p>На прошивці 01xx або 02xx із GEM 3.x ця карта не працює; для таких магнітол README тулбокса описує спеціальну версію. GEM 3.5 і нижче не можуть запускати скрипти.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**3. Підготовка**

<p>Вставте карту <strong>‹тулбокс›</strong> у слот SD1.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**4. Меню**

<p>Утримуйте MENU, щоб відкрити сервісний режим, відкрийте оновлення ПЗ, натисніть Update, виберіть SD-карту, пункт &quot;MIBStd2_Online_Approval&quot; і натисніть Start.</p>

<p><code>Software update/versions › Update › SD card › MIBStd2_Online_Approval › Start</code></p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox">github.com</a>

**5. Очікування**

<p>Магнітола кілька разів перезапуститься.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox">github.com</a>

**6. Перевірка**

<p>Відкрийте сервісне меню, потім Testmode і зелене інженерне меню та виберіть &quot;mibstd2_toolbox&quot;.</p>

<p><code>Testmode › Green Engineering Menu › mibstd2_toolbox</code></p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox">github.com</a>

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

**1. Меню**

<p>Якщо після встановлення блок 5F показує помилку 1556, запустіть у тулбоксі &quot;Clean SWDL history and keep only non-duplicated FW updates&quot;, перезапустіть магнітолу й видаліть помилку.</p>

<p><code>Tools › Clean SWDL history and keep only non-duplicated FW updates</code></p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**2. Попередження**

<p>Перш ніж щось змінити, тулбокс копіює оригінальні файли магнітоли в папку backup на цій карті. Не чіпайте цю папку і збережіть її на комп'ютер, перш ніж форматувати карту.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

### Джерела

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a> · <a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox">github.com</a>

Джерела перевірено · 2026-12-05

---

[Каталог інструкцій](https://github.com/dronchik123124/VAG-Flash/wiki/UK-Procedures)

<!-- Managed by Publish guides -->
