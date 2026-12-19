[Посібник VAG Flash](https://github.com/dronchik123124/VAG-Flash/wiki) · [English](https://github.com/dronchik123124/VAG-Flash/wiki/EN-developer-mode-5f) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/uk/developer-mode/5f/)

## Увімкнення режиму розробника в блоці 5F

<p>Усі сімейства</p>

> [!WARNING]
> Перевірте сумісність у розділі «Підготовка». Тут показано всі варіанти. Виконуйте лише кроки зі свого рецепта. Точні мітки носіїв і цільову версію звіряйте в застосунку. У каталозі немає позначки про перевірку цієї процедури.

### Кроки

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

### Джерела

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MQB%20CODING/5F%20-%20Enabling%20Developer%20Mode%20and%20Hidden%20Menu/index.md">github.com</a> · <a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox">github.com</a>

Джерела перевірено · 2026-12-05

---

[Каталог інструкцій](https://github.com/dronchik123124/VAG-Flash/wiki/UK-Procedures)

<!-- Managed by Publish guides -->
