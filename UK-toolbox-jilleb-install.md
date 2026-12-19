[Посібник VAG Flash](https://github.com/dronchik123124/VAG-Flash/wiki) · [English](https://github.com/dronchik123124/VAG-Flash/wiki/EN-toolbox-jilleb-install) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/uk/toolbox/jilleb-install/)

## Встановлення MIB2 High Toolbox

<p><strong>Лише для експертів</strong> · MIB2 High, MIB2.5 High</p>

> [!WARNING]
> Перевірте сумісність у розділі «Підготовка». Тут показано всі варіанти. Виконуйте лише кроки зі свого рецепта. Точні мітки носіїв і цільову версію звіряйте в застосунку. У каталозі немає позначки про перевірку цієї процедури.

### Кроки

**1. Попередження**

<p>Якщо встановлено старішу версію цього тулбокса, не користуйтеся функцією оновлення в зеленому меню. Встановіть цю версію наново через оновлення ПЗ.</p>

<a href="https://github.com/jilleb/mib2-toolbox/releases/tag/v4.1">github.com</a>

**2. Підготовка**

<p>Вставте карту <strong>‹тулбокс›</strong> у слот SD1. Переконайтеся, що це єдина SD-карта в магнітолі.</p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/README.md">github.com</a>

**3. Меню**

<p>Утримуйте MENU, доки не з'явиться сервісний екран, відкрийте версії ПЗ, натисніть Update угорі праворуч, виберіть SD-карту і пункт &quot;MQB Coding MIB2 Toolbox&quot;.</p>

<p><code>Software updates/versions › Update › MQB Coding MIB2 Toolbox</code></p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/README.md">github.com</a>

**4. Очікування**

<p>Магнітола кілька разів перезапуститься, а потім покаже список модулів. У рядку Toolbox має бути Y.</p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/README.md">github.com</a>

**5. В авто**

<p>Коли магнітола запитає, чи очистити коди помилок, можна натиснути Cancel.</p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/README.md">github.com</a>

**6. Перевірка**

<p>Утримуйте MENU, відкрийте Testmode і зелене меню розробника та знайдіть меню &quot;mqbcoding&quot;. На старіших магнітолах натомість утримуйте MENU приблизно 10 секунд.</p>

<p><code>Testmode › mqbcoding</code></p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/README.md">github.com</a>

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

**1. Попередження**

<p>Тулбокс записує резервні копії та дампи в папки Backup і Dump на цій карті. Збережіть їх на комп'ютер, перш ніж форматувати карту.</p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/Toolbox/scripts/util_backup.sh">github.com</a>

### Джерела

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/README.md">github.com</a> · <a href="https://github.com/jilleb/mib2-toolbox/releases/tag/v4.1">github.com</a>

Джерела перевірено · 2026-12-05

---

[Каталог інструкцій](https://github.com/dronchik123124/VAG-Flash/wiki/UK-Procedures)

<!-- Managed by Publish guides -->
