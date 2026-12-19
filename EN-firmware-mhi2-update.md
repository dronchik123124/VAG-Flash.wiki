[VAG Flash handbook](https://github.com/dronchik123124/VAG-Flash/wiki) · [Українська](https://github.com/dronchik123124/VAG-Flash/wiki/UK-firmware-mhi2-update) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/en/firmware/mhi2-update/)

## Update the firmware on MIB2 High

<p>MIB2 High, MIB2.5 High</p>

> [!WARNING]
> Use Prepare to check compatibility. This page shows all variants. Follow only the steps that match your recipe. Get the exact drive labels and target version from the app. This procedure has no verification mark in the catalog.

### Steps

**1. Prepare**

<p>Connect a battery charger to the car. Do not run the update on engine power.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Kessy%20%26%20Updates/index.md">github.com</a>

**2. Warning**

<p>Do not start the engine and do not run any diagnostics during the update. On cars with keyless entry, leaving the car with the key switches the ignition off and aborts the update.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Kessy%20%26%20Updates/index.md">github.com</a>

**3. Menu**

<p><strong>Applies only to</strong> · Expert mode</p>

<p>For a user-defined update, enable it in the green menu first, leave the green menu without restarting, take out the M.I.B. card and insert the firmware card.</p>

<p><code>=&gt;M.I.B.&lt;= › advanced_settings › SWDL_FW_Updates › Enable user defined SWDL</code></p>

<a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/blob/V3.6.0/esd/Launcher-sda0.esd">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/Conversion%20of%20CN%20JP%20KR%20TW%20US%20to%20EU/index.md">github.com</a>

**4. Prepare**

<p>Insert the <strong>‹firmware›</strong> card.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a>

**5. Menu**

<p>In Software update/version, choose Update and the firmware card. Verify <strong>‹target version in your recipe›</strong> before starting. Use Standard only if the package and equipment match the instructions for your vehicle.</p>

<p><code>Software update/version › Update</code></p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a>

**6. Warning**

<p>Check the amplifier before starting. The documented user-defined procedure leaves AMP16*APN, AMP_BAO_P3 and Bose6416* at N where applicable. Stop if the module list or equipment differs. Incorrect selection can erase amplifier parameters.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/Conversion%20of%20CN%20JP%20KR%20TW%20US%20to%20EU/index.md">github.com</a> · <a href="https://driver.top/exp/470587/">driver.top</a>

**7. Wait · About 40 min**

<p>A standard update takes about 20 minutes, a full one with every package set to Y about 40 minutes. The unit restarts several times.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a>

**8. Check**

<p>Review the installed modules. After the final restart, read the train and MU again. Update Garage before planning the next step.</p>

<a href="https://driver.top/exp/470587/">driver.top</a> · <a href="https://github.com/jilleb/mib2-toolbox/blob/master/README.md">github.com</a>

### If it fails

[If an MIB2 High update fails](https://github.com/dronchik123124/VAG-Flash/wiki/EN-recovery-mhi2)

**1. Warning**

<p>Do not cancel an update that shows an error and do not switch the unit off. A cancelled update can leave the unit unusable.</p>

<a href="https://github.com/harman-f/MHI2_MIB2_AIO_FW_Update_Template/wiki/Trouble-shooting">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a>

**2. Decision**

<p>On a read error, leave the unit in update mode, take the card out, prepare the same files on another card, insert it and press Retry.</p>

<p>Bad SD cards are the most common cause of failed updates.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a> · <a href="https://github.com/harman-f/MHI2_MIB2_AIO_FW_Update_Template/wiki/Trouble-shooting">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/Prepare-M.I.B-SD-card-&amp;-install-M.I.B">github.com</a>

**3. Warning**

<p>A black or stationary screen does not establish that installation has stopped. Keep power stable, record any error and ask qualified service for the recovery procedure for this unit.</p>

<a href="https://github.com/harman-f/MHI2_MIB2_AIO_FW_Update_Template/wiki/Trouble-shooting">github.com</a>

**4. Warning**

<p>If the unit lost power during a flash, it can usually be recovered, but get help from the toolbox community before trying anything else. Note any error code the unit shows.</p>

<a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/Prepare-M.I.B-SD-card-&amp;-install-M.I.B">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/SWDLClient---Error-Code-tables">github.com</a>

### After the update

[After an MIB2 High firmware update](https://github.com/dronchik123124/VAG-Flash/wiki/EN-after-update-mhi2)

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

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20%26%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Kessy%20%26%20Updates/index.md">github.com</a> · <a href="https://driver.top/exp/470587/">driver.top</a>

Sources checked · 2026-12-16

---

[Procedure library](https://github.com/dronchik123124/VAG-Flash/wiki/EN-Procedures)

<!-- Managed by Publish guides -->
