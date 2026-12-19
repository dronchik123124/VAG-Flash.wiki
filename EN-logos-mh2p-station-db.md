[VAG Flash handbook](https://github.com/dronchik123124/VAG-Flash/wiki) · [Українська](https://github.com/dronchik123124/VAG-Flash/wiki/UK-logos-mh2p-station-db) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/en/logos/mh2p-station-db/)

## Install a radio station logo database on MH2p

<p>MIB2 High Plus</p>

> [!WARNING]
> Use Prepare to check compatibility. This page shows all variants. Follow only the steps that match your recipe. Get the exact drive labels and target version from the app. This procedure has no verification mark in the catalog.

### Steps

**1. Prepare**

<p>This needs the Q3Team GEM screens on the unit (a ModKit fork) and the green engineering menu, which needs developer mode and FEC 00000700 in 5F. The database file VW_STL_DB.sqlite must sit at the root of the card, with logos at 320 by 240.</p>

<a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/README.md">github.com</a> · <a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/scripts/q3t_update_rsdb.sh">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Useful%20documents/Key%20combinations%20and%20shortcuts/index.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

**2. In the car**

<p>With the unit running, insert the card and open the green engineering menu with two fingers in the lower-right corner of the screen.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Useful%20documents/Key%20combinations%20and%20shortcuts/index.md">github.com</a>

**3. Menu**

<p>Open &quot;RSDB Q3Team&quot; and run &quot;Backup RSDB (radiostation logo database) to SD/USB&quot; first. The current database is copied to the backup folder on the card.</p>

<p><code>RSDB Q3Team › Backup RSDB (radiostation logo database) to SD/USB</code></p>

<a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/q3t_rsdb.esd">github.com</a> · <a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/scripts/q3t_backup_rsdb.sh">github.com</a>

**4. Menu**

<p>Run &quot;Update Radiostation logo database (RSDB) from SD/USB&quot;. The script copies VW_STL_DB.sqlite from the card to the unit.</p>

<p><code>RSDB Q3Team › Update Radiostation logo database (RSDB) from SD/USB</code></p>

<a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/q3t_rsdb.esd">github.com</a> · <a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/scripts/q3t_update_rsdb.sh">github.com</a>

**5. In the car**

<p>Restart the unit by holding the volume knob for 10 seconds.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Useful%20documents/Key%20combinations%20and%20shortcuts/index.md">github.com</a>

### If it fails

**1. Decision**

<p>To go back, copy the file from the backup folder to the root of the card and run the update entry again.</p>

<a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/scripts/q3t_backup_rsdb.sh">github.com</a> · <a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/Storage/gemfiles/scripts/q3t_update_rsdb.sh">github.com</a>

### After the update

**1. In the car**

<p>If logos are missing, save the radio presets again so the logos are taken from the new database.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a>

### Sources

<a href="https://github.com/t0chk/Q3Team-MH2p-GEM/blob/main/README.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/RadioStationLogo%20%20RSDB/index.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Useful%20documents/Key%20combinations%20and%20shortcuts/index.md">github.com</a>

Sources checked · 2026-12-11

---

[Procedure library](https://github.com/dronchik123124/VAG-Flash/wiki/EN-Procedures)

<!-- Managed by Publish guides -->
