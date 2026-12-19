[VAG Flash handbook](https://github.com/dronchik123124/VAG-Flash/wiki) · [Українська](https://github.com/dronchik123124/VAG-Flash/wiki/UK-toolbox-mh2p-modkit-install) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/en/toolbox/mh2p-modkit-install/)

## Install the MH2p SD ModKit

<p>MIB2 High Plus</p>

> [!WARNING]
> Use Prepare to check compatibility. This page shows all variants. Follow only the steps that match your recipe. Get the exact drive labels and target version from the app. This procedure has no verification mark in the catalog.

### Steps

**1. Prepare**

<p>Pick your brand and mods in the MH2p ModKit web builder and download the bundle. VAG Flash imports it from Downloads, checks that Data and Meta are at its root and writes it to <strong>‹toolbox›</strong>.</p>

<a href="https://lawpaul.github.io/MH2p_SD_ModKit_Site/">lawpaul.github.io</a>

**2. Prepare**

<p>On an SD card, make sure the lock slider is in the unlocked position.</p>

<a href="https://lawpaul.github.io/MH2p_SD_ModKit_Site/">lawpaul.github.io</a>

**3. In the car**

<p>Start the vehicle and keep it running, then insert <strong>‹toolbox›</strong>.</p>

<a href="https://lawpaul.github.io/MH2p_SD_ModKit_Site/">lawpaul.github.io</a>

**4. Wait**

<p>Within about 10 seconds the unit reboots and installs the update by itself. It takes a few minutes, reboots a few times and shows red engineering menu pages. Do not touch the unit meanwhile.</p>

<a href="https://lawpaul.github.io/MH2p_SD_ModKit_Site/">lawpaul.github.io</a>

**5. In the car**

<p>When the prompt &quot;Please remove update media&quot; appears, remove <strong>‹toolbox›</strong>. The unit reboots into normal mode with the mods installed or uninstalled.</p>

<a href="https://lawpaul.github.io/MH2p_SD_ModKit_Site/">lawpaul.github.io</a>

### If it fails

**1. Decision**

<p>&quot;update not supported&quot; or no reaction means the card format or the folder layout is wrong. Prepare it again with VAG Flash.</p>

<a href="https://lawpaul.github.io/MH2p_SD_ModKit_Site/">lawpaul.github.io</a>

**2. Decision**

<p>&quot;Can't start update because BEM level is set to LEVEL 1&quot; means the engine was off. Run the update with the vehicle running.</p>

<a href="https://lawpaul.github.io/MH2p_SD_ModKit_Site/">lawpaul.github.io</a>

**3. Decision**

<p>An error number part way through usually means a faulty card. Prepare another card and try again.</p>

<a href="https://lawpaul.github.io/MH2p_SD_ModKit_Site/">lawpaul.github.io</a>

**4. Decision**

<p>After the ModKit has run once, a card with failsafe.sh at its root is run early at start-up, which can undo a mistake and leave a boot loop. Ask in the ModKit community before you write one.</p>

<a href="https://github.com/LawPaul/MH2p_SD_ModKit/blob/main/README.md">github.com</a>

### After the update

**1. Check**

<p>Put the card into the computer and look in the Logs folder; each mod writes its own log there.</p>

<a href="https://lawpaul.github.io/MH2p_SD_ModKit_Site/">lawpaul.github.io</a>

**2. Decision**

<p>To remove a mod later, build a card with the same mod and an empty uninstall.txt in its folder under Mods.</p>

<a href="https://lawpaul.github.io/MH2p_SD_ModKit_Site/">lawpaul.github.io</a> · <a href="https://github.com/LawPaul/MH2p_SD_ModKit/blob/main/README.md">github.com</a>

### Sources

<a href="https://lawpaul.github.io/MH2p_SD_ModKit_Site/">lawpaul.github.io</a> · <a href="https://github.com/LawPaul/MH2p_SD_ModKit/blob/main/README.md">github.com</a>

Sources checked · 2026-12-11

---

[Procedure library](https://github.com/dronchik123124/VAG-Flash/wiki/EN-Procedures)

<!-- Managed by Publish guides -->
