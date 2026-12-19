[VAG Flash handbook](https://github.com/dronchik123124/VAG-Flash/wiki) · [Українська](https://github.com/dronchik123124/VAG-Flash/wiki/UK-after-update-mhi2) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/en/after-update/mhi2/)

## After an MIB2 High firmware update

<p>MIB2 High, MIB2.5 High</p>

> [!WARNING]
> Use Prepare to check compatibility. This page shows all variants. Follow only the steps that match your recipe. Get the exact drive labels and target version from the app.

### Steps

**1. Check**

<p><strong>Applies only to</strong> · <code>MHI2Q_*_AUG22_*</code></p>

<p>If Ukrainian is available, select it in the MMI language settings. Check the instrument cluster separately. Its firmware determines which languages it supports.</p>

<a href="https://driver.top/exp/470587/">driver.top</a>

**2. Decision**

<p>Check 5F for a software version management fault (SVM, 1555). If confirmed, resolve it with the M.I.B. &quot;SVM fix&quot; function, or with official SVM if you have ODIS access.</p>

<p><code>=&gt;M.I.B.&lt;= › advanced_settings › SVM_fix › Fix SVM error</code></p>

<a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/blob/V3.6.0/esd/Launcher-sda0.esd">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/M.I.B-functions">github.com</a> · <a href="https://driver.top/exp/470587/">driver.top</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/Custom%20FW%20Updates/MHI2_ER_AU57x_K3663_1%20MU1425%20AIO/index.md">github.com</a>

**3. Check**

<p>Open the green engineering menu. If the toolbox entry is gone, install the toolbox again from its card.</p>

<a href="https://driver.top/exp/470587/">driver.top</a>

**4. In the car**

<p>If station logos are missing, press and hold each radio preset to save it again; the logo is then taken from the database.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

**5. Check**

<p>If you used personal POIs, check that they still appear. If they are missing, check package compatibility before importing them again.</p>

<a href="https://chefranov.name/poi/">chefranov.name</a>

**6. Decision**

<p>The Gracenote music database comes as a separate package and installs like a normal software update.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Parameterization%20Study/Gracenote%20DB/index.md">github.com</a>

### Sources

<a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/M.I.B-functions">github.com</a> · <a href="https://driver.top/exp/470587/">driver.top</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

Sources checked · 2026-12-16

---

[Procedure library](https://github.com/dronchik123124/VAG-Flash/wiki/EN-Procedures)

<!-- Managed by Publish guides -->
