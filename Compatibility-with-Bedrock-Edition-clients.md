# Bedrock Edition Compatibility Patches

The pack has WIP compatibility “patches” for Bedrock Edition players connected using GeyserMC.

To access these compatibility patches, you first must turn them on by setting EnableCompatibilityTools to 1 in the scoreboard objective OldCombatSettings, as the toggle is not yet available in the configuration menu.

After that, you need to mark a player as a Bedrock user.
To mark a player as a Bedrock user you must use `/tag` to add the ‘bedrock’ tag to the player, like `/tag add Player bedrock`. This will then make the pack recognize that player as a Bedrock Edition user, and apply the compatibility patches to them.

Currently, there is 1 compatibility patch in the pack at this time: 

## Sword Blocking Patch

Update: Bedrock clients can block without this now as of 1.21.90 or, latest geyser not sure which, by pressing use item/place block. Doesn’t visually block, but it works like blocking does. However, just like any sort of item using that the client doesn’t know it can do, the effects of blocking don’t happen until after the server tells the client it should be blocking, which is mainly ping dependent. It is recommended to use this method of blocking over using this compatibility tool as it is more stable than this.

This patch allows bedrock players to use Sword Blocking by giving them a shield in their offhand that acts the same as a sword in terms of blocking mechanics, allowing the player to block like they would with a shield, by sneaking.

When the shield is given, all the information about the previous item in the offhand slot is stored in the shield’s custom data, including the item’s id, count, and components. When a bedrock player no longer holds a sword on their mainhand, the item that was originally in the offhand, if any, before the shield was given will be restored.

Unlike some Minecraft plugins/mods that emulate sword blocking by giving the player a shield that doesn’t actually exist, the shield added by this patch very much exists and can be taken out of the offhand like any other shield, which causes a few issues, such as the item originally in the offhand not getting restored after the sword is no longer in the mainhand (item can get restored, if you put the shield back in the offhand) and the ability to get infinite amounts of the shield since if the shield is removed from the offhand another gets added in its place. Though, this shield isn’t as good as an actual one as it has the same damage protection as sword blocking does, and gets removed anyways when it enters the offhand of a bedrock player. This patch also causes a dupe glitch when Disable Modern PVP Items and Return Materials of Disabled Items are both enabled, as when you hold a sword as a bedrock player, you get the shield and then the shield immediately gets removed and 5 planks and 1 iron drop on the ground, then the pack gives another shield and the same thing happens, for as long as the player holds the sword. This will get fixed soon.