[VAG Flash handbook](https://github.com/dronchik123124/VAG-Flash/wiki) · [Українська](https://github.com/dronchik123124/VAG-Flash/wiki/UK-logos-mhi2-station-db) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/en/logos/mhi2-station-db/)

## Install a radio station logo database on MIB2 High

<p>MIB2 High</p>

> [!WARNING]
> Use Prepare to check compatibility. This page shows all variants. Follow only the steps that match your recipe. Get the exact drive labels and target version from the app. This procedure has no verification mark in the catalog.

### Steps

**1. Prepare**

<p>The database file VW_STL_DB.sqlite must sit in the folder Radiostations on the card that holds the MIB2 High toolbox. VAG Flash writes it there. The toolbox must already be installed on the unit.</p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/Toolbox/scripts/install_rsdb.sh">github.com</a>

**2. Warning**

<p>For MHI2Q and for units converted from CN, RoW or US to EU, the MIB wiki points to the logo database version 1.10.52 and not the latest official one. Check the version page before you use another database.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

**3. In the car**

<p>Insert the card, open the green engineering menu and start the toolbox.</p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/README.md">github.com</a>

**4. Menu**

<p>Run &quot;Install new Radio Station DB&quot;. The script saves a backup of the current database and copies the new one to /net/mmx/mnt/boardbook/RSDB/.</p>

<p><code>Various › Install new Radio Station DB</code></p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/Toolbox/scripts/install_rsdb.sh">github.com</a> · <a href="https://github.com/jilleb/mib2-toolbox/blob/master/Toolbox/GEM/mqb-various.esd">github.com</a>

**5. In the car**

<p>When the script says it is done, restart the unit.</p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/Toolbox/scripts/install_rsdb.sh">github.com</a>

### If it fails

**1. Decision**

<p>The toolbox makes a backup of the old database on the card before it copies the new one. Keep the card until you are sure the logos work.</p>

<a href="https://github.com/jilleb/mib2-toolbox/blob/master/Toolbox/scripts/install_rsdb.sh">github.com</a>

### After the update

**1. In the car**

<p>If logos are missing, press and hold each radio preset so the station is saved again and its logo is taken from the database.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

### Sources

<a href="https://github.com/jilleb/mib2-toolbox">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

Sources checked · 2026-12-07

---

[Procedure library](https://github.com/dronchik123124/VAG-Flash/wiki/EN-Procedures)

<!-- Managed by Publish guides -->
