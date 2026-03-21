# **BannerMOTD - A server list MOTD plugin to make your server unique**

## Replace plain text with a full 264 × 16 px banner

![showcase of BannerMOTD](https://cdn.modrinth.com/data/cached_images/ee4cb7d834c5a20cd73082e69fc85c34b645afee.png)


## How it works

In Minecraft 1.21.9, a new text system feature called **object text components** was introduced.

This allows you to embed player heads (with skin IDs) in chat, GUIs, and the MOTD. and the skin renders, which means we can fill the MOTD with player heads and assign them specific skins to form a complete image (banner).

![example banner motd](https://cdn.modrinth.com/data/cached_images/7b04b8bf54db00d1369af56ddabb7355222221e1.png)

The [BannerMOTD generator](https://github.com/jirka086/BannerMOTD-generator) takes a PNG file named `mymotd` (264 × 16 px), splits it into 66 player head skins, uploads them, and generates a JSON file ready to be used by this plugin.

---

## Setup

### 1. Generate your `motd.json` from an image

1. Download the BannerMOTD generator here and edit the example banner `mymotd.png`.
2. Install the required Python libraries:

   ```
   pip install requests Pillow
   ```
3. Run the generator:

   ```
   python generator.py
   ```
4. A folder containing your `motd.json` made from your `mymotd.png` should appear.

### 2. Install the plugin

1. Download the plugin from [Modrinth](https://modrinth.com/project/bannermotd) and put it in your plugins folder.
2. (Re)start your server to generate the `BannerMOTDplus` folder.
3. Open the folder and place your `motd.json` inside. Adjust the plugin config if needed.
4. Restart the server.

Your MOTD should now display as the banner you created.

---

## Features

* Banner-style MOTD
* Custom “outdated version” message
* Option to force an “outdated version” message

![custom out of date text](https://cdn.modrinth.com/data/cached_images/fc75cd97472f6b1fa5e913b95c64a31070ea0a10.png)

* Hide player count

![hidden players](https://cdn.modrinth.com/data/cached_images/8e67f3d55d47319f5e0405e7a3e306a7e667d905.png)

* Fake player count support
* Compatibility with older Minecraft versions (without **object text components**)

  * Displays a fallback MOTD from config
  * Supports MOTD from `server.properties` or other MOTD plugins

---

## any issue including not just the generator but the main plugin [BannerMOTD on Modrinth](https://modrinth.com/project/bannermotd) can be made here!
## you can [support with donation at ko-fi](https://ko-fi.com/jirka086)
