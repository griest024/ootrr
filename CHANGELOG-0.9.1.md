# OOTRR 0.9.1

A fix-up release. There are no new features and no new settings. It fixes logic rules, a few softlocks and a crash, some wrong shop and hint texts, and it follows Longshot's newer builds.

## Before you update

- **Finish your current seeds and races on the version that made them.** The same seed and settings give a different result now.
- **Some Kakariko Village and Kokiri Forest locations have new names.** If your plandomizer file or settings name a location there, check that name.
- **Longshot:** builds are now named `OOTRR-<seed>`, without the `zz_` in front. Switch the mod on in the Mods tab and drag it to the bottom of the list.

## Logic

- **Shops with shop shuffle off** now need the wallet for their prices. Before, the 600 rupee Goron and Zora Tunics counted as buyable with no wallet.
- **Fire Temple:** the boss door only asks for the Boss Key. The room before it asks for the Goron Tunic, or for Nayru's Love together with the Hover Boots.
- **Haunted Wasteland chest:** the Bow counts too, not only a fire source.
- **Gossip Stone fairies:** the Song of Storms calls them too.
- **Gerudo Valley Octorok Grotto** needs the Iron Boots as well as the Silver Gauntlets.
- **Gold Skulltulas:**
  - **Gerudo Fortress, archery range:** the Hookshot is enough. It asked for the Longshot.
  - **Goron City, centre platform:** needs the Hookshot and the night.
  - **Outside Ganon's Castle:** needs the Hookshot, also when Gold Skulltulas are not shuffled.
  - **Zora's Fountain, hidden cave:** needs the Lens of Truth, also when Gold Skulltulas are not shuffled.
  - **Death Mountain Trail, above Dodongo's Cavern and on the falling rocks path:** they wait for the night.
  - **Desert Colossus, tree:** needs the Longshot.
  - **Spirit Temple, boulder room:** needs the Song of Time.
  - **Lake Hylia, lab crate:** needs the Zora Tunic.
  - **Kakariko, near the gate guard and on the house under construction:** the two had each other's place in the game.

## Locations

- **Kakariko Village pots and crates:**
  - Their names follow where they stand in the remake.
  - A pot that is there for both child and adult is one check with one name, without "child" or "adult" in it.
  - Each pot and crate is matched to its own object in the remake.
  - Crates that do not exist in the remake are gone, and **Kak Near Windmill Crate** is new.
- **Kokiri Forest:**
  - Grass, rock, rupee and Gossip Stone names and rules were corrected, and entries that matched nothing in the game are gone.
  - Nine patches of grass that the grass shuffle did not have are now part of it.
  - The Gossip Stones are named **KF Near LW Entrance Gossip Stone**, **KF Deku Tree Gossip Stone Left** and **KF Deku Tree Gossip Stone Right**.

## Softlocks and crashes

- **Light Arrows scene and the Rainbow Bridge:** the scene with Zelda in the Temple of Time could never play in some orders, and with it the vanilla Rainbow Bridge never appeared. This happened when the Forest Temple was beaten after the Shadow and Spirit Temples, or when Sheik taught the Prelude of Light after them. Neither moves the story back any more.
- **Crash while an area loads:** some builds crashed the game when it created a character or object whose files the seed had made larger. The game is now told the new sizes.
- **Kokiri Sword:** going back to childhood no longer hands you a Kokiri Sword you never found.

## Time savers

- **Dampé's race:**
  - Dampé offers the first race until its chest is opened. Before, he went by whether you owned a Hookshot.
  - He only asks about the Hookshot while you carry one.
- **Fishing pond:** the owner's lines now say that any fish wins the prize, as the time saver already made true. English only.

## Shops and hints

- **Shop shuffle, owned shield or tunic:** when you pick a Deku Shield, Hylian Shield, Goron Tunic or Zora Tunic you already own in a shop that does not normally sell it, the keeper no longer names a different item. He still refuses the sale, as the game does.
- **Market Potion Shop Free Bottle:** with another item in place of the free bottle, a child with no empty bottle only heard that the shop opens soon. The keeper now says he needs an empty bottle.
- **Ice Traps:**
  - Gossip Stones and the characters who say where an item is never point at an Ice Trap that looks like that item.
  - When a character's own reward is an Ice Trap, the hint names it the way the game shows it, spelling mistake included.

## Longshot and Archipelago

- **`mod.toml`:** Longshot no longer reads `mod.json`, so a seed could show twice in the Mods tab, once as missing. Builds now write `mod.toml`, and an old `mod.json` in the folder is deleted.
- **Mod order:** the folder name no longer decides which mod wins. Keep the seed at the bottom of the Mods tab list. The Run page and the README say so.
- **Archipelago client:** it finds the game whatever Longshot names its program. Longshot's nightly builds run the game as `longshot-game.exe`, which the client did not look for, so it could not link.

## Website

- **Sound effect files:** the website could skip some sound effect links that the desktop app read. Both now read them the same way.
