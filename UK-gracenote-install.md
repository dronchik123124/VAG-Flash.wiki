[Посібник VAG Flash](https://github.com/dronchik123124/VAG-Flash/wiki) · [English](https://github.com/dronchik123124/VAG-Flash/wiki/EN-gracenote-install) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/uk/gracenote/install/)

## Оновлення музичної бази Gracenote на MIB2 High

<p>MIB2 High, MIB2.5 High</p>

> [!WARNING]
> Перевірте сумісність у розділі «Підготовка». Тут показано всі варіанти. Виконуйте лише кроки зі свого рецепта. Точні мітки носіїв і цільову версію звіряйте в застосунку. У каталозі немає позначки про перевірку цієї процедури.

### Кроки

**1. Підготовка**

<p>VAG Flash відформатував картку у FAT32 і поклав metainfo2.txt та папку Gracenote2 в її корінь. Пакет позначений як оновлення для користувача, тому його можна встановити зі звичайного меню налаштувань магнітоли. Безпечно вийміть картку з комп'ютера.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Parameterization%20Study/Gracenote%20DB/index.md">github.com</a> · <a href="https://mibvault.com/files/MHI2%20-%20HARMAN/Gracenote">mibvault.com</a>

**2. Підготовка**

<p>Увімкніть запалювання й вставте картку в слот SD магнітоли. Оновлення не запускається само; запустіть його з меню, описаного нижче.</p>

<a href="https://static.nhtsa.gov/odi/tsbs/2019/MC-10163842-0001.pdf">static.nhtsa.gov</a>

**3. Меню**

<p><strong>Лише для</strong> · <code>MHI2_ER_AU*</code>, <code>MHI2Q_ER_AU*</code></p>

<p>На A3, A6 або A7 відкрийте MENU, Setup MMI, System Update. На TT, R8, Q7 або A4 (B9) відкрийте MENU, Settings, ліву опцію, System maintenance, System update. Виберіть картку SD і запустіть оновлення. Audi описує ці меню для оновлення карт; власники повідомляють, що Gracenote встановлюється з того самого меню.</p>

<a href="https://static.nhtsa.gov/odi/tsbs/2019/MC-10163842-0001.pdf">static.nhtsa.gov</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/issues/357">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/discussions/211">github.com</a>

**4. Меню**

<p><strong>Лише для</strong> · <code>MHI2_ER_VW*</code></p>

<p>Натисніть MENU, відкрийте Setup і в розділі Version information натисніть &quot;Update software&quot;. Виберіть картку SD і запустіть оновлення. Volkswagen описує це меню для оновлення карт; підтверджень для Gracenote поки немає.</p>

<p><code>MENU › Setup › Version information › Update software</code></p>

<a href="https://app-connect.volkswagen.com/mapupdates/manuals/Discover_Pro_Januar_2023.pdf">app-connect.volkswagen.com</a>

**5. Меню**

<p><strong>Лише для</strong> · <code>MHI2_ER_SK*</code></p>

<p>Відкрийте Settings, System information і пункт оновлення ПЗ (посібник Skoda також пропонує його в налаштуваннях навігації в розділі Version information). Виберіть картку SD і виконуйте вказівки на екрані. Skoda описує це меню для оновлення карт; підтверджень для Gracenote поки немає.</p>

<a href="https://updateportal.skoda-auto.com/Download/columbus_MIB_2.pdf">updateportal.skoda-auto.com</a>

**6. Меню**

<p><strong>Лише для</strong> · <code>MHI2_ER_SE*</code></p>

<p>Натисніть кнопку інформаційно-розважальної системи, відкрийте Settings, System information і натисніть Update. Виконуйте вказівки на екрані. SEAT описує це меню для навігаційних даних; підтверджень для Gracenote поки немає.</p>

<p><code>Settings › System information › Update</code></p>

<a href="https://www.seat.com/datamanual-manual/ateca/my20_w48/en-uk/ATECA_11_19_EN.pdf">www.seat.com</a>

**7. Меню**

<p>Якщо меню налаштувань не пропонує оновлення, утримуйте MENU приблизно 5 секунд, щоб відкрити сервісний режим, відкрийте Software update/version, виберіть картку SD і продовжіть оновлення. MIB wiki називає Gracenote серед пакетів, які встановлюють у такий спосіб.</p>

<p><code>Software update/version › Update</code></p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20&amp;%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/%22hidden-menus%22---key-combinations">github.com</a>

**8. Очікування**

<p>Магнітола покаже Gracenote2 Database і скопіює приблизно 1,3 ГБ. Не вимикайте запалювання й не виймайте картку, доки магнітола не повідомить про завершення оновлення.</p>

<a href="https://mibvault.com/files/MHI2%20-%20HARMAN/Gracenote">mibvault.com</a> · <a href="https://static.nhtsa.gov/odi/tsbs/2019/MC-10163842-0001.pdf">static.nhtsa.gov</a>

**9. Попередження**

<p>У сервісному режимі магнітола позначає старішу за встановлену версію як (D) і не дає її вибрати. Один власник повернувся з v23 на старішу версію через меню System maintenance на Audi. Не плануйте повернення до старішої бази.</p>

<a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/issues/357">github.com</a>

### Якщо не вдалося

**1. Рішення**

<p>Якщо жодне меню не пропонує оновлення, перевірте, що картка у FAT32, що metainfo2.txt і папка Gracenote2 лежать у корені картки й що після запису VAG Flash на ній не з'явилися інші файли. Рівну або старішу версію магнітола не пропонує.</p>

<a href="https://static.nhtsa.gov/odi/tsbs/2019/MC-10163842-0001.pdf">static.nhtsa.gov</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/issues/357">github.com</a>

**2. Рішення**

<p>Власники повідомляють про збої зі старішими базами. На одному R8 версії v21 і v22 зупинялися на 35 відсотках з повідомленням &quot;update interrupted&quot;. На кількох Audi після v23 зникли обкладинки й повернулися після встановлення v22. Запишіть текст помилки та версію, перш ніж пробувати знову.</p>

<a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/discussions/211">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/issues/357">github.com</a>

### Після оновлення

**1. Перевірка**

<p>Увімкніть доріжку з диска або підключеного пристрою й перевірте, чи з'являються виконавець та обкладинка.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Parameterization%20Study/Gracenote%20DB/index.md">github.com</a>

**2. Перевірка**

<p><strong>Лише для</strong> · <code>MHI2Q_ER_AUG22_*</code></p>

<p>Якщо автомобіль має Audi virtual cockpit, перевірте обкладинку тієї самої композиції на приладовій панелі та на екрані MMI.</p>

<a href="https://driver.top/exp/470587/">driver.top</a>

### Джерела

<a href="https://driver.top/exp/470587/">driver.top</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Parameterization%20Study/Gracenote%20DB/index.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20&amp;%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/issues/357">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/discussions/211">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/%22hidden-menus%22---key-combinations">github.com</a> · <a href="https://mibvault.com/files/MHI2%20-%20HARMAN/Gracenote">mibvault.com</a> · <a href="https://static.nhtsa.gov/odi/tsbs/2019/MC-10163842-0001.pdf">static.nhtsa.gov</a> · <a href="https://app-connect.volkswagen.com/mapupdates/manuals/Discover_Pro_Januar_2023.pdf">app-connect.volkswagen.com</a> · <a href="https://updateportal.skoda-auto.com/Download/columbus_MIB_2.pdf">updateportal.skoda-auto.com</a> · <a href="https://www.seat.com/datamanual-manual/ateca/my20_w48/en-uk/ATECA_11_19_EN.pdf">www.seat.com</a>

Джерела перевірено · 2026-12-18

---

[Каталог інструкцій](https://github.com/dronchik123124/VAG-Flash/wiki/UK-Procedures)

<!-- Managed by Publish guides -->
