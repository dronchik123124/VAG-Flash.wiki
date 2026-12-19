[VAG Flash handbook](https://github.com/dronchik123124/VAG-Flash/wiki) · [Українська](https://github.com/dronchik123124/VAG-Flash/wiki/UK-firmware-mst2-update) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/en/firmware/mst2-update/)

## Update the firmware on MIB2 Standard

<p>MIB2 Standard</p>

> [!WARNING]
> Use Prepare to check compatibility. This page shows all variants. Follow only the steps that match your recipe. Get the exact drive labels and target version from the app. This procedure has no verification mark in the catalog.

### Steps

**1. Prepare**

<p>Connect a battery charger to the car and do not start the engine during the update.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Kessy%20%26%20Updates/index.md">github.com</a>

**2. Prepare**

<p>Use a separate FAT32 SD with the update files at its root. Remove other SD cards and insert <strong>‹firmware›</strong> into SD1. Keep the original navigation card safe.</p>

<a href="https://www.clubseatleon.net/viewtopic.php?f=9&amp;start=3045&amp;t=118140">www.clubseatleon.net</a> · <a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**3. Menu**

<p>For a standard update, hold MENU for about 3 seconds. Select the SD card in the update menu. Check that the target is <strong>‹target version in your recipe›</strong> before choosing Start and Next. Stop if it differs.</p>

<p><code>MENU › Software update/versions › Update › SD card</code></p>

<a href="https://www.clubseatleon.net/viewtopic.php?f=9&amp;start=3045&amp;t=118140">www.clubseatleon.net</a> · <a href="https://www.youtube.com/watch?v=6FlHM9VZl_s">www.youtube.com</a>

**4. Menu**

<p><strong>Applies only to</strong> · Expert mode</p>

<p>Only as an alternative for an installed olli991 toolbox with Testmode available, use manual SWDL. Select all, then review the modules before installation. Skip this route if you chose Standard.</p>

<p><code>Testmode › SWDL › Software Download Manual Download › Start Download › Select all</code></p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**5. Warning**

<p><strong>Applies only to</strong> · Expert mode</p>

<p>To keep the toolbox, open cpu or cpuplus and untick the esd_sec module. If it stays ticked, the update deletes the toolbox.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**6. Wait**

<p>Allow the unit to restart. Do not remove the card or interrupt power during installation.</p>

<a href="https://www.clubseatleon.net/viewtopic.php?f=9&amp;start=3045&amp;t=118140">www.clubseatleon.net</a>

**7. Check**

<p>After completion, check the installed train and MU. Save them in Garage before planning another update.</p>

<a href="https://vagupdate.com/faqs">vagupdate.com</a>

### If it fails

[If an MIB2 Standard update fails](https://github.com/dronchik123124/VAG-Flash/wiki/EN-recovery-mst2)

**1. Decision**

<p>If the unit does not read the card, prepare it again on another card. Bad and fake SD cards are the most common cause of failures.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Bench%20Setup%20%26%20Tools/SD%20card%20testing/index.md">github.com</a>

**2. Warning**

<p>If the unit restarts over and over after a firmware update, the coding may select a skin the new firmware does not have. Get help before changing the coding.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MST2%20TechniSat%20Preh/02xx%20to%2004xx%20firmware%20update/index.md">github.com</a>

**3. Decision**

<p>Changes made with the toolbox can be undone with its restore functions, which use the backup/ folder on the toolbox card.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**4. Warning**

<p>A unit that no longer starts at all needs an emergency download through a serial adapter with the unit opened. This is bench work; get help from the toolbox community.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MST2%20TechniSat%20Preh/MIB%20STD2%20Network%20and%20Logging/Recovery%20via%20Emergency%20Download/index.md">github.com</a>

### After the update

[After an MIB2 Standard update](https://github.com/dronchik123124/VAG-Flash/wiki/EN-after-update-mst2)

**1. Menu**

<p>If 5F shows fault 1556, open the toolbox in the green engineering menu, run &quot;Clean SWDL history and keep only non-duplicated FW updates&quot;, restart the unit and clear the fault.</p>

<p><code>Tools › Clean SWDL history and keep only non-duplicated FW updates</code></p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**2. Check**

<p>Open the green engineering menu. If the toolbox entry is gone, the firmware update removed it; install the toolbox again.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**3. In the car**

<p>If station logos are missing, press and hold each radio preset to save it again; the logo is then taken from the database.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

### Sources

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a> · <a href="https://www.clubseatleon.net/viewtopic.php?f=9&amp;start=3045&amp;t=118140">www.clubseatleon.net</a> · <a href="https://www.youtube.com/watch?v=6FlHM9VZl_s">www.youtube.com</a>

Sources checked · 2026-12-16

---

[Procedure library](https://github.com/dronchik123124/VAG-Flash/wiki/EN-Procedures)

<!-- Managed by Publish guides -->
