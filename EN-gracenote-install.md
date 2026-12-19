[VAG Flash handbook](https://github.com/dronchik123124/VAG-Flash/wiki) · [Українська](https://github.com/dronchik123124/VAG-Flash/wiki/UK-gracenote-install) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/en/gracenote/install/)

## Update the Gracenote music database on MIB2 High

<p>MIB2 High, MIB2.5 High</p>

> [!WARNING]
> Use Prepare to check compatibility. This page shows all variants. Follow only the steps that match your recipe. Get the exact drive labels and target version from the app. This procedure has no verification mark in the catalog.

### Steps

**1. Prepare**

<p>VAG Flash has formatted the card as FAT32 and put metainfo2.txt and the Gracenote2 folder in its root. The package marks itself as a user update, so the unit's own settings menu can install it. Eject the card safely before you take it out of the computer.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Parameterization%20Study/Gracenote%20DB/index.md">github.com</a> · <a href="https://mibvault.com/files/MHI2%20-%20HARMAN/Gracenote">mibvault.com</a>

**2. Prepare**

<p>With the ignition on, insert the card into an SD slot of the unit. The update does not start by itself; start it from the menu below.</p>

<a href="https://static.nhtsa.gov/odi/tsbs/2019/MC-10163842-0001.pdf">static.nhtsa.gov</a>

**3. Menu**

<p><strong>Applies only to</strong> · <code>MHI2_ER_AU*</code>, <code>MHI2Q_ER_AU*</code></p>

<p>On an A3, A6 or A7 open MENU, Setup MMI, System Update. On a TT, R8, Q7 or A4 (B9) open MENU, Settings, the left option, System maintenance, System update. Choose the SD card and start the update. Audi documents these menus for map updates; owners report that Gracenote installs from the same menu.</p>

<a href="https://static.nhtsa.gov/odi/tsbs/2019/MC-10163842-0001.pdf">static.nhtsa.gov</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/issues/357">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/discussions/211">github.com</a>

**4. Menu**

<p><strong>Applies only to</strong> · <code>MHI2_ER_VW*</code></p>

<p>Press MENU, open Setup and, under Version information, press &quot;Update software&quot;. Choose the SD card and start the update. Volkswagen documents this menu for map updates; no report yet confirms Gracenote from it.</p>

<p><code>MENU › Setup › Version information › Update software</code></p>

<a href="https://app-connect.volkswagen.com/mapupdates/manuals/Discover_Pro_Januar_2023.pdf">app-connect.volkswagen.com</a>

**5. Menu**

<p><strong>Applies only to</strong> · <code>MHI2_ER_SK*</code></p>

<p>Open Settings, System information and the software update item (the Skoda guide also offers it in the navigation settings under Version information). Choose the SD card and follow the screen. Skoda documents this menu for map updates; no report yet confirms Gracenote from it.</p>

<a href="https://updateportal.skoda-auto.com/Download/columbus_MIB_2.pdf">updateportal.skoda-auto.com</a>

**6. Menu**

<p><strong>Applies only to</strong> · <code>MHI2_ER_SE*</code></p>

<p>Press the infotainment key, open Settings, System information and press Update. Follow the screen. SEAT documents this menu for navigation data; no report yet confirms Gracenote from it.</p>

<p><code>Settings › System information › Update</code></p>

<a href="https://www.seat.com/datamanual-manual/ateca/my20_w48/en-uk/ATECA_11_19_EN.pdf">www.seat.com</a>

**7. Menu**

<p>If the settings menu does not offer the update, hold MENU for about 5 seconds to open the service mode, open Software update/version, choose the SD card and continue with the update. The MIB wiki lists Gracenote among the packages installed this way.</p>

<p><code>Software update/version › Update</code></p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20&amp;%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/%22hidden-menus%22---key-combinations">github.com</a>

**8. Wait**

<p>The unit lists Gracenote2 Database and copies about 1.3 GB. Keep the ignition on and leave the card in until the unit reports that the update is finished.</p>

<a href="https://mibvault.com/files/MHI2%20-%20HARMAN/Gracenote">mibvault.com</a> · <a href="https://static.nhtsa.gov/odi/tsbs/2019/MC-10163842-0001.pdf">static.nhtsa.gov</a>

**9. Warning**

<p>In the service mode the unit marks an older version than the installed one with (D) and greys it out. One owner went back from v23 to an older version through the Audi System maintenance menu. Do not plan to return to an older database.</p>

<a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/issues/357">github.com</a>

### If it fails

**1. Decision**

<p>If no menu offers the update, check that the card is FAT32, that metainfo2.txt and the Gracenote2 folder are in the root of the card and that no other files were added after VAG Flash wrote it. An equal or older version is not offered.</p>

<a href="https://static.nhtsa.gov/odi/tsbs/2019/MC-10163842-0001.pdf">static.nhtsa.gov</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/issues/357">github.com</a>

**2. Decision**

<p>Owners report failures with older databases. On one R8, v21 and v22 stopped at 35 percent with &quot;update interrupted&quot;. On several Audi units, cover art disappeared after v23 and returned after v22 was installed. Note the error text and the version before you try again.</p>

<a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/discussions/211">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/issues/357">github.com</a>

### After the update

**1. Check**

<p>Play a track from a CD or a connected device and see whether artist and cover art appear.</p>

<a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Parameterization%20Study/Gracenote%20DB/index.md">github.com</a>

**2. Check**

<p><strong>Applies only to</strong> · <code>MHI2Q_ER_AUG22_*</code></p>

<p>If the car has Audi virtual cockpit, check the same track there and on the MMI display.</p>

<a href="https://driver.top/exp/470587/">driver.top</a>

### Sources

<a href="https://driver.top/exp/470587/">driver.top</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/General%20information/Parameterization%20Study/Gracenote%20DB/index.md">github.com</a> · <a href="https://github.com/LateAlways/mibwiki-mirror/blob/main/docs/MHI2%20MHI2Q%20Harman%20Aisin/Recovery/Conversion%20&amp;%20Cross-flashing/FW%20Update%20-%20SWDL/MHI2%20Q%20%20screens/index.md">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/issues/357">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/discussions/211">github.com</a> · <a href="https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/%22hidden-menus%22---key-combinations">github.com</a> · <a href="https://mibvault.com/files/MHI2%20-%20HARMAN/Gracenote">mibvault.com</a> · <a href="https://static.nhtsa.gov/odi/tsbs/2019/MC-10163842-0001.pdf">static.nhtsa.gov</a> · <a href="https://app-connect.volkswagen.com/mapupdates/manuals/Discover_Pro_Januar_2023.pdf">app-connect.volkswagen.com</a> · <a href="https://updateportal.skoda-auto.com/Download/columbus_MIB_2.pdf">updateportal.skoda-auto.com</a> · <a href="https://www.seat.com/datamanual-manual/ateca/my20_w48/en-uk/ATECA_11_19_EN.pdf">www.seat.com</a>

Sources checked · 2026-12-18

---

[Procedure library](https://github.com/dronchik123124/VAG-Flash/wiki/EN-Procedures)

<!-- Managed by Publish guides -->
