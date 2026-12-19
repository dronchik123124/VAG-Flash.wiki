[Посібник VAG Flash](https://github.com/dronchik123124/VAG-Flash/wiki) · [English](https://github.com/dronchik123124/VAG-Flash/wiki/EN-after-update-mhi2) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/uk/after-update/mhi2/)

## Після оновлення прошивки MIB2 High

<p>MIB2 High, MIB2.5 High</p>

> [!WARNING]
> Перевірте сумісність у розділі «Підготовка». Тут показано всі варіанти. Виконуйте лише кроки зі свого рецепта. Точні мітки носіїв і цільову версію звіряйте в застосунку.

### Кроки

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

<a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/M.I.B-functions">github.com</a> · <a href="https://driver.top/exp/470587/">driver.top</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

Джерела перевірено · 2026-12-16

---

[Каталог інструкцій](https://github.com/dronchik123124/VAG-Flash/wiki/UK-Procedures)

<!-- Managed by Publish guides -->
