# Sonic-2-Absolute-Setup-Tutorial-on-macOS
This is a better tutorial on how to setup Sonic 2 Absolute on macOS

## Prerequisites
* [UTM](https://getutm.app) or [Parallels Desktop](https://www.parallels.com/fr/products/desktop/?utm_medium=cpc&utm_source=google&utm_term=parallels%20desktop&utm_content=kwd-1272122968&utm_id=43693326&extensionid=&matchtype=e&device=c&devicemodel=&creative=670225888732&network=g&placement=&x-source=ppc-ggl&campaign_name=PDfM-B-FR-PS-Consolidated&gad_source=1&gad_campaignid=43693326&gbraid=0AAAAAD-bykCwqcvlK76BfIjK9DQY5x6uJ&gclid=Cj0KCQiAw8TYBhCLARIsAORGCx6nLuEkKGDz8UsYT4c-y8EMtNMA-DMfSK1DOVyuWwIjmWaj_G9fKQ8aAt8FEALw_wcB)

* Your legally obtained Data.rsdk of Sonic 1 or 2 (2013)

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

## Installing S1F and S2A
### <ins>UTM:</ins>
1. Get the installers from [here](https://teamforeverdev.github.io/projects.html)
2. 


## Step 4: Setting up the RSDKv4 Engine for Sonic 2 Absolute
This step will be the last step of setting up Sonic 2 Absolute.

Shut down your Windows VM or just simply close it and close UTM.

Now, on your Mac, create a folder somewhere, such as in "/Applications/" so you could put the RSDKv4.app you got from the .dmg file and the Data, Scripts and Mods folders as well.

Then open the .dmg file and move RSDKv4.app to the folder you just created, and also move the Data, Scripts and Mods folders from the setup folder to the same folder as the RSDKv4.app.

Finally click on RSDKv4.app and you could finally play Sonic 2 Absolute v1.2.1 on macOS!

### You thought that was the end? Because now that you finished setting up S2A on your Mac, let's install some mods in the game!

## Step 5: Installing Mods!
To install mods you need to download some mods, here, this is where you can download mods: https://gamebanana.com/games/15019 

Once you downloaded the mods you like, extract them and put them in the Mods folder where your RSDKv4.app is located in.

Then, enable your mod or mods in-game and you could finally play S2A with mods on macOS!

Later, you can customise the app icon and rename it to make it look better!

### If you have any issues please tell me. Btw I'm not great at coding so if you use technical terms, I might have trouble understanding them

