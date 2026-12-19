[Посібник VAG Flash](https://github.com/dronchik123124/VAG-Flash/wiki) · [English](https://github.com/dronchik123124/VAG-Flash/wiki/EN-firmware-mhi2-update) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/uk/firmware/mhi2-update/)

## Оновлення прошивки MIB2 High

<p>MIB2 High, MIB2.5 High</p>

> [!WARNING]
> Перевірте сумісність у розділі «Підготовка». Тут показано всі варіанти. Виконуйте лише кроки зі свого рецепта. Точні мітки носіїв і цільову версію звіряйте в застосунку. У каталозі немає позначки про перевірку цієї процедури.

### Кроки

**1. Підготовка**

<p>Підключіть до автомобіля зарядний пристрій для акумулятора. Не запускайте оновлення, коли магнітола живиться від працюючого двигуна.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Kessy%20%26%20Updates/index.md">github.com</a>

**2. Попередження**

<p>Не заводьте двигун і не запускайте жодної діагностики під час оновлення. В автомобілях із безключовим доступом, якщо вийти з ключем, запалювання вимкнеться й оновлення перерветься.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Kessy%20%26%20Updates/index.md">github.com</a>

**3. Меню**

<p><strong>Лише для</strong> · Режим експерта</p>

<p>Для оновлення в режимі користувача спершу ввімкніть його в зеленому меню, вийдіть із зеленого меню без перезапуску, вийміть карту M.I.B. і вставте карту з прошивкою.</p>

<p><code>=&gt;M.I.B.&lt;= › advanced_settings › SWDL_FW_Updates › Enable user defined SWDL</code></p>

<a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/blob/V3.6.0/esd/Launcher-sda0.esd">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/Conversion%20of%20CN%20JP%20KR%20TW%20US%20to%20EU/index.md">github.com</a>

**4. Підготовка**

<p>Вставте карту <strong>‹прошивка›</strong>.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a>

**5. Меню**

<p>У Software update/version виберіть Update і карту прошивки. Звірте <strong>‹цільовій версії в рецепті›</strong> перед запуском. Використовуйте Standard лише за відповідності пакета й обладнання інструкції для вашого авто.</p>

<p><code>Software update/version › Update</code></p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a>

**6. Попередження**

<p>До запуску перевірте підсилювач. В описаній процедурі ручного оновлення для відповідних модулів AMP16*APN, AMP_BAO_P3 і Bose6416* залишають N. Зупиніться, якщо список модулів або обладнання відрізняється. Помилковий вибір може стерти параметри підсилювача.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/Conversion%20of%20CN%20JP%20KR%20TW%20US%20to%20EU/index.md">github.com</a> · <a href="https://driver.top/exp/470587/">driver.top</a>

**7. Очікування · Приблизно 40 хв**

<p>Стандартне оновлення триває приблизно 20 хвилин, повне з усіма пакетами Y - приблизно 40 хвилин. Магнітола кілька разів перезапуститься.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a>

**8. Перевірка**

<p>Перегляньте встановлені модулі. Після останнього перезапуску знову перевірте трейн і MU. Оновіть Гараж перед плануванням наступного кроку.</p>

<a href="https://driver.top/exp/470587/">driver.top</a> · <a href="https://github.com/jilleb/mib2-toolbox/blob/master/README.md">github.com</a>

### Якщо не вдалося

[Якщо оновлення MIB2 High не вдалося](https://github.com/dronchik123124/VAG-Flash/wiki/UK-recovery-mhi2)

**1. Попередження**

<p>Не скасовуйте оновлення, яке показує помилку, і не вимикайте магнітолу. Скасоване оновлення може зробити магнітолу непрацездатною.</p>

<a href="https://github.com/harman-f/MHI2_MIB2_AIO_FW_Update_Template/wiki/Trouble-shooting">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a>

**2. Рішення**

<p>Якщо сталася помилка читання, залиште магнітолу в режимі оновлення, вийміть карту, підготуйте ті самі файли на іншій карті, вставте її та натисніть Retry.</p>

<p>Неякісні SD-карти - найчастіша причина невдалих оновлень.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a> · <a href="https://github.com/harman-f/MHI2_MIB2_AIO_FW_Update_Template/wiki/Trouble-shooting">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/Prepare-M.I.B-SD-card-&amp;-install-M.I.B">github.com</a>

**3. Попередження**

<p>Чорний або нерухомий екран не доводить, що встановлення припинилося. Підтримуйте стабільне живлення, запишіть помилку та зверніться до фахівця щодо відновлення цієї магнітоли.</p>

<a href="https://github.com/harman-f/MHI2_MIB2_AIO_FW_Update_Template/wiki/Trouble-shooting">github.com</a>

**4. Попередження**

<p>Якщо магнітола втратила живлення під час прошивання, її зазвичай можна відновити, але перед будь-якими діями зверніться по допомогу до спільноти тулбокса. Запишіть код помилки, який показує магнітола.</p>

<a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/Prepare-M.I.B-SD-card-&amp;-install-M.I.B">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/SWDLClient---Error-Code-tables">github.com</a>

### Після оновлення

[Після оновлення прошивки MIB2 High](https://github.com/dronchik123124/VAG-Flash/wiki/UK-after-update-mhi2)

**1. Перевірка**

<p><strong>Лише для</strong> · <code>MHI2Q_*_AUG22_*</code></p>

<p>Якщо українська мова доступна, виберіть її в налаштуваннях мови MMI. Окремо перевірте приладову панель. Перелік мов залежить від її власної прошивки.</p>

<a href="https://driver.top/exp/470587/">driver.top</a>

**2. Рішення**

<p>Перевірте блок 5F на помилку керування версіями ПЗ (SVM, 1555). Якщо вона є, усуньте її функцією M.I.B. &quot;SVM fix&quot; або офіційним SVM, якщо маєте доступ до ODIS.</p>

<p><code>=&gt;M.I.B.&lt;= › advanced_settings › SVM_fix › Fix SVM error</code></p>

<a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/blob/V3.6.0/esd/Launcher-sda0.esd">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/M.I.B-functions">github.com</a> · <a href="https://driver.top/exp/470587/">driver.top</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/Custom%20FW%20Updates/MHI2_ER_AU57x_K3663_1%20MU1425%20AIO/index.md">github.com</a>

**3. Перевірка**

<p>Відкрийте зелене інженерне меню. Якщо пункту тулбокса немає, встановіть тулбокс ще раз зі своєї карти.</p>

<a href="https://driver.top/exp/470587/">driver.top</a>

**4. В авто**

<p>Якщо логотипи радіостанцій зникли, натисніть і утримуйте кожну збережену станцію, щоб зберегти її знову; логотип тоді підтягнеться з бази.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

**5. Перевірка**

<p>Якщо користувалися власними POI, перевірте, чи їх видно. Якщо вони зникли, перевірте сумісність пакета перед повторним імпортом.</p>

<a href="https://chefranov.name/poi/">chefranov.name</a>

**6. Рішення**

<p>Музична база Gracenote постачається окремим пакетом і встановлюється як звичайне оновлення ПЗ.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Parameterization%20Study/Gracenote%20DB/index.md">github.com</a>

### Джерела

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Kessy%20%26%20Updates/index.md">github.com</a> · <a href="https://driver.top/exp/470587/">driver.top</a>

Джерела перевірено · 2026-12-16

---

[Каталог інструкцій](https://github.com/dronchik123124/VAG-Flash/wiki/UK-Procedures)

<!-- Managed by Publish guides -->
