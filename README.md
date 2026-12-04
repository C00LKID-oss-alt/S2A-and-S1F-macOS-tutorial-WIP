# Sonic-2-Absolute-Setup-Tutorial-on-macOS
This is a better tutorial on how to setup Sonic 2 Absolute on macOS

## Prerequisites
* [UTM](https://getutm.app) or [Parallels Desktop](https://www.parallels.com/fr/products/desktop/?utm_medium=cpc&utm_source=google&utm_term=parallels%20desktop&utm_content=kwd-1272122968&utm_id=43693326&extensionid=&matchtype=e&device=c&devicemodel=&creative=670225888732&network=g&placement=&x-source=ppc-ggl&campaign_name=PDfM-B-FR-PS-Consolidated&gad_source=1&gad_campaignid=43693326&gbraid=0AAAAAD-bykCwqcvlK76BfIjK9DQY5x6uJ&gclid=Cj0KCQiAw8TYBhCLARIsAORGCx6nLuEkKGDz8UsYT4c-y8EMtNMA-DMfSK1DOVyuWwIjmWaj_G9fKQ8aAt8FEALw_wcB)

* Your legally obtained Data.rsdk of Sonic 1 or 2 (2013). **Make sure its in your Downloads folder**.

* [The macOS port of S1F and S2A](https://github.com/Sappharad/Sonic-1-2-2013-Decompilation/releases/tag/v1.3.3-rsdkv4-plus-dec2026)

## Getting ISO image (UTM ONLY)
1. Download **CrystalFetch from the Apple Store**.
2. Then select these options:
* **Version** = **Windows 11**
* **Build** = **Latest**
* **Architecture** = Apple Silicon or Intel (Depends on what Mac you're on).
* **Language** = (Whatever language you want).
* **Edition** = (Leave it blank).
3. Now click **"Download..."** and wait for a bit.
4. Then if it asks you to move it somewhere, choose your **"Downloads" folder**.

Now you have an **ISO image file**!

## Creating a Windows VM
### <ins>UTM:</ins>
1. Open UTM and click on the "+" button.
2. Click on "**Virtualize**" and select "**Windows**".
3. Go to the "**Windows**" section and select these options:
* **Install Windows 10 or higher**: ✅ **(ticked)**
* **Boot ISO image**: (select the **ISO image** in your Downloads folder)
* **Install drivers and SPICE tools**: ✅ **(ticked)**
4. Now continue until the "**Shared Directory**" section and choose these options:
* **Path**: "**Downloads Folder**"
* **Share is read only**: ❌ **(unticked)**
5. Now continue all the way to the end and finish.

> ### To setup Windows in the VM, watch this [video](https://youtu.be/3W-Dm12UiRQ).

### <ins>Parallels Desktop:</ins>
Unlike UTM, for this one, you **do not need an ISO image** or configure it.

All you need to do, is to follow the instructions [here](https://www.parallels.com/products/desktop/welcome/?tailored_ux=1). 

## Installing S1F and S2A in a VM
### <ins>UTM:</ins>
1. Get the installers from [here](https://teamforeverdev.github.io/projects.html).
2. Then open the installer, and click on "Choose File".
3. Then in File Explorer, find "This PC" in the sidebar and click on it.
4. Then find the external drive (Z: drive) and click on it. You'll realise it's your Mac's Downloads folder.
5. Then click on the Data.rsdk.
6. Finally, wait for it to finish.

### <ins>Parallels Desktop:</ins>
1. Open Parallels Desktop and click on "**Mac Files**" on your Desktop
## Step 5: Installing Mods!
To install mods you need to download some mods, here, this is where you can download mods: https://gamebanana.com/games/15019 

Once you downloaded the mods you like, extract them and put them in the Mods folder where your RSDKv4.app is located in.

Then, enable your mod or mods in-game and you could finally play S2A with mods on macOS!

Later, you can customise the app icon and rename it to make it look better!

### If you have any issues please tell me. Btw I'm not great at coding so if you use technical terms, I might have trouble understanding them

