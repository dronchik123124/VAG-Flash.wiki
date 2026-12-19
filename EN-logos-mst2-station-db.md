[VAG Flash handbook](https://github.com/dronchik123124/VAG-Flash/wiki) · [Українська](https://github.com/dronchik123124/VAG-Flash/wiki/UK-logos-mst2-station-db) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/en/logos/mst2-station-db/)

## Install a radio station logo database on MIB2 Standard

<p>MIB2 Standard</p>

> [!WARNING]
> Use Prepare to check compatibility. This page shows all variants. Follow only the steps that match your recipe. Get the exact drive labels and target version from the app. This procedure has no verification mark in the catalog.

### Steps

**1. Prepare**

<p>The database file VW_STL_DB.sqlite (or stl.1vw) must sit in the folder custom/stationdb on the card that holds the olli991 toolbox. VAG Flash writes it there. The toolbox must already be installed on the unit.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/cpu/onlineservices/1/default/tsd/etc/persistence/esd/scripts/copy_stationdb.sh">github.com</a>

**2. Warning**

<p>On a unit converted from CN, RoW or US to EU, the MIB wiki points to the logo database version 1.10.52 and not the latest official one. Check the version page before you use another database.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

**3. In the car**

<p>Insert the card, open the green engineering menu and start the toolbox.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/README.md">github.com</a>

**4. Menu**

<p>Run &quot;Copy radio station logo DB to unit&quot;. The script saves a backup of the current database to the card, copies the new one to /tsd/etc/stationdb/ and deletes the logo cache.</p>

<p><code>customization › advanced › Copy radio station logo DB to unit</code></p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/cpu/onlineservices/1/default/tsd/etc/persistence/esd/scripts/copy_stationdb.sh">github.com</a> · <a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/toolbox/gem/cpu/onlineservices/1/default/tsd/etc/persistence/esd/mibstd2-advanced.esd">github.com</a>

**5. In the car**

<p>When the script says it is done, restart the unit.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/cpu/onlineservices/1/default/tsd/etc/persistence/esd/scripts/copy_stationdb.sh">github.com</a>

### If it fails

**1. Decision**

<p>If the script says the database file is not found, check that the file is named VW_STL_DB.sqlite or stl.1vw and lies in custom/stationdb on the card that has the toolbox folder.</p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/cpu/onlineservices/1/default/tsd/etc/persistence/esd/scripts/copy_stationdb.sh">github.com</a>

**2. Menu**

<p>To go back to the previous database, run &quot;Restore radio station logo DB from backup&quot;.</p>

<p><code>customization › advanced › Restore radio station logo DB from backup</code></p>

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox/blob/master/toolbox/gem/cpu/onlineservices/1/default/tsd/etc/persistence/esd/mibstd2-advanced.esd">github.com</a>

### After the update

**1. In the car**

<p>If logos are missing, press and hold each radio preset so the station is saved again and its logo is taken from the database.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

### Sources

<a href="https://github.com/olli991/mib-std2-pq-zr-toolbox">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

Sources checked · 2026-12-07

---

[Procedure library](https://github.com/dronchik123124/VAG-Flash/wiki/EN-Procedures)

<!-- Managed by Publish guides -->
