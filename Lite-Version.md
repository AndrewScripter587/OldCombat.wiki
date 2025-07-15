# Lite Version
The Lite version of Old Combat is a version of the datapack that is very downsized, dropping features for performance and more stability (and a smaller file size, but this is a datapack, that doesn't really matter because datapacks aren't large enough to have their file size matter). Lite is recommended for servers or computers with weaker hardware and/or RAM/CPU limits, and for people who don't really care about customizing the pack.

Several features are removed, such as:
- Disable Sprinting
- Fishing Bobbers Go Further
- Disable Attack Sounds
- Almost the entire 2nd page of the chat config, excluding:
  - Old Fishing Bobber Velocity
  - Mobs see further

Features that are removed will be replaced in the config by this text:

<img width="530" height="33" alt="image" src="https://github.com/user-attachments/assets/eaba85e4-ffe7-4d6b-a614-2a8e457c2c2c" />

Hovering over it will show what would be there if you weren't using lite, as well as a generic message telling you that the feature doesn't exist in lite:

<img width="1220" height="109" alt="image" src="https://github.com/user-attachments/assets/273de851-a2a4-45a4-b6f9-2aa277074871" />

## Ultra-Lite
The Ultra-Lite version is the exact same, except also cuts out more features, mainly ones that iterate through multiple slots of a player inventory (that weren't already removed by Lite), such as old tooltips.

If you want to enable Ultra-Lite, you'll have to set `ultralite` to true in the datapack code. To do so, do the following:
1. Open src/oldcombat.mcb in the text editor or code editor of your choice
2. find the following lines of code:
``` js
    lite_compile = false
    ultralite = false
```
(either line can have true or false in it, both are false in this example)

3. Set both `ultralite` and `lite_compile` to true

Next, we need to install MC-Build. If you already have MC-Build installed, skip to step 8. To do this, we need to do stuff with node.js and the command line.

4. Download and install Node.js if you don't have it installed.
5. Download and install NPM (Node Package Manager) if you don't have it installed.
6. Open Command Prompt (Windows) or Terminal (MacOS/Linux).
7. In the terminal, run `npm install mc-build` to install MC-Build.

Next, we build the datapack.

8. Navigate to the datapack's root directory (the folder that contains pack.mcmeta and the src directory)
9. Open the terminal there.
  - On Windows 11, in Windows Explorer, right click the background (not anything in the folder, that'll bring something different up) and press Open in Terminal.
  - On Linux, most file managers have the same steps as windows explorer, if it doesn't, research how to do it.
  - I don't use a Mac so I don't know if Finder has an Open In Terminal option.
10. In the terminal, run `mcb build` to build the datapack.
11. (Optional) compress the data directory and pack.mcmeta into a zip file for easier movement.

Congrats, you did it! now add the newly built pack to a world.

### Ultra-Lite without the Lite

If you for some reason want to keep the features Lite removes, but not keep the features Ultra-Lite removes, follow the same steps as turning Ultra-Lite on, except set `lite_compile` to false while keeping `ultralite` true.
Congrats, you're weird now.
Note: Doing this will not replace the config options for features that ultralite removes with the "Unavailable" text mentioned above.