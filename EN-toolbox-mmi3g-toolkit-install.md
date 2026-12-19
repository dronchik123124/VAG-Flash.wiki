[VAG Flash handbook](https://github.com/dronchik123124/VAG-Flash/wiki) · [Українська](https://github.com/dronchik123124/VAG-Flash/wiki/UK-toolbox-mmi3g-toolkit-install) · [GitHub Pages](https://dronchik123124.github.io/VAG-Flash/en/toolbox/mmi3g-toolkit-install/)

## Run an MMI3G-Toolkit card on Audi MMI 3G and 3G+

<p>Audi MMI 3G High, Audi MMI 3G Plus</p>

> [!WARNING]
> Use Prepare to check compatibility. This page shows all variants. Follow only the steps that match your recipe. Get the exact drive labels and target version from the app. This procedure has no verification mark in the catalog.

### Steps

**1. Prepare**

<p>Pick the modules in the MMI3G-Toolkit web builder and save the card zip. VAG Flash imports it from Downloads, checks it and writes it to the SDHC card <strong>‹toolbox›</strong>.</p>

<p>The unit reads SDHC cards up to 32 GB only, FAT32. SDXC cards do not work in MMI 3G+.</p>

<a href="https://github.com/dspl1236/MMI3G-Toolkit/blob/main/README.md">github.com</a> · <a href="https://static.nhtsa.gov/odi/tsbs/2023/MC-10233737-0001.pdf">static.nhtsa.gov</a>

**2. In the car · About 3 min**

<p>Start the car and let the MMI boot fully, about 3 minutes, until navigation, media and phone all work.</p>

<a href="https://github.com/dspl1236/MMI3G-Toolkit/blob/main/README.md">github.com</a>

**3. In the car**

<p>Insert the <strong>‹toolbox›</strong> card into SD slot 1 or 2. The card runs only when it goes into a running unit; if it was already in at start-up, take it out and put it back.</p>

<a href="https://github.com/dspl1236/MMI3G-Toolkit/blob/main/README.md">github.com</a>

**4. Wait**

<p>Wait for the card to finish. Most MMI 3G+ units show each step and then DONE or FAILED; other units show simpler picture screens.</p>

<a href="https://github.com/dspl1236/MMI3G-Toolkit/blob/main/README.md">github.com</a>

**5. In the car**

<p>Remove the card.</p>

<a href="https://github.com/dspl1236/MMI3G-Toolkit/blob/main/README.md">github.com</a>

**6. Menu**

<p>To see new screens, open the green engineering menu. Hold CAR and BACK on the 3G+ in the A6, A7 and A8; CAR and MENU on the 3G+ in the A4, A5 and Q5 (B8.5); CAR and SETUP on 3G High and RNS-850.</p>

<a href="https://github.com/dspl1236/MMI3G-Toolkit/blob/main/README.md">github.com</a>

### If it fails

**1. Decision**

<p>If the screen shows FAILED or nothing happens, open the builder's &quot;Check card&quot; tab on the computer and pick the card. It shows which modules finished, which failed and their last lines.</p>

<a href="https://github.com/dspl1236/MMI3G-Toolkit/blob/main/README.md">github.com</a>

**2. In the car**

<p>To restart the MMI, hold MENU, the rotary knob and the upper-right soft key for about 3 seconds.</p>

<a href="https://github.com/dspl1236/MMI3G-Toolkit/blob/main/README.md">github.com</a>

### After the update

**1. Check**

<p>Open &quot;Check card&quot; once more. It flags private files the modules left on the card, such as Wi-Fi keys, and can delete them. Do not keep such a card in the glovebox.</p>

<a href="https://github.com/dspl1236/MMI3G-Toolkit/blob/main/README.md">github.com</a>

### Sources

<a href="https://github.com/dspl1236/MMI3G-Toolkit/blob/main/README.md">github.com</a> · <a href="https://pages.hausofdub.com/dspl1236/MMI3G-Toolkit/">pages.hausofdub.com</a> · <a href="https://static.nhtsa.gov/odi/tsbs/2023/MC-10233737-0001.pdf">static.nhtsa.gov</a>

Sources checked · 2026-12-11

---

[Procedure library](https://github.com/dronchik123124/VAG-Flash/wiki/EN-Procedures)

<!-- Managed by Publish guides -->
