# (Potential Frequent Asked Questions And Why)
There's a really big answer in the bottom so buckle up for some words.
## Q: Where do put this?
A: In the mods folder. Make sure both the addons and Restoration Mod itself are not in the same folder.

Y: Crashes the game. I think the game is trying to hook the same code twice which I don't think it can do.
## Q: Who's HeavyGunner?
A: I had thoughts of making an April Fools captain since we have HHHTDFH that represents Halloween. You can visit this off-site wiki page [here](https://the-official-gayday-resmed.fandom.com/wiki/Heavy_Gunner) to get his basic lore.

Y: Reading the code and asking for help made me feel confident enough to make another unit.
## Q: MY GAME CRASHED!!!
A: First, that's not a Q. Second, put it in Issues. Do not ask the Restoration Mod Crew to help you out in the Discord.

Always check the crashlog on what caused the crash. If game ran out of memory, lower the texture quality and/or get [Clear Texture Cache](https://pd2mods.z77.fr/clear_texture_cache.html)

Y: In the `Troubleshooting` forum tab, there is a category called "💢 Modified Install" which is basically tampering with the mod's code and/or assets. I don't want to give the devs more problems to deal with because of my antics.
## Q: (Feature) is broken. Can you fix?
A: Unfortunately no. The best thing I can do at lua is reading some of the code and stitching code together.

Y: I do not have the talent in writing lua. Especially in an engine that's extremely outdated.
## Q: WTF WHY DID RANDOM UNITS JUST GET DELETED?!?!
A: Honestly, I have no clue.

There is footage of units turning into air from [this video](https://youtu.be/Tx2xr7eYgng?t=285) at 4:48. I could ask the devs but I don't think they're willing to take the time out of their lives to help some nobody with a fork less stable than the normal dev branch.

## Q: Why are the units getting crusty when I stay in a heist long enough?
A: Hell if I know, but it's probably the game running out of memory.

Y: 32bit limitations. We all hate 32bit payday.

## Q: Why is Undercover/Boiling Point crashing?
A: I don't know how to make it not. Gold, Dev, and crashlog don't give me any hints about it on why.

## Q: Why is the game stuck on 99% loading when I attempt to enter another heist?
A: Hell if I know.

## Q: What's the point of the branch `fanscout-predev-epicness`?
A: Mainly for a more stable version of the fork. This was forked before the new models we're added so and it came with a boatload of problems. The only major problems to deal with for now are:

* Cloakers hard crashing the entire lobby when they kick the host (Not sure when this is fixed, when it does I'll remove this)
* Zombie heists being broken (WHICH CRUEL TRANCE RESIDES REEEEEE)
* Something something contours
* NYPD and LAPD, Normal to Very Hard
* Big Oil D2

Y: (Buckle up and get your reaction images ready, because I ordered a yappachino for your eyes)

Due to the limitation of Payday 2's executable being 32bit, it can only hold a max up to 4GB of assets in memory. Anymore and the game closes.

To get around most of the limitations, the devs programmed to mod's package system to override the vanilla texture instead of making a new one with a different name. It's to ensure the mod can load the necessary assets without bloating the memory addresses.

This normally wouldn't be an issue since most vanilla units never spawn anyways. Unfortunately, on the 23 of May, Kasane Teto posted this image in the `#dev-branch` channel of the Restoration Mod Discord.

![image](https://github.com/user-attachments/assets/c173d1a4-0a54-41e4-8a70-117498950a8a)

This is what happens when you override the vanilla textures with a different atlas. This is because the texture files has the pixels in a different place compared to the vanilla texture.

And by trying to use a mod to fix the vanilla unit, the redesign gets messed up instead.

![image](https://github.com/user-attachments/assets/0193a262-1214-46d6-a1f7-108694e82dba)

Prior to the dev-epicness merge, vanilla unit redesign textures had the same atlas of the vanilla unit. Depicted bellow is a GenSec Heavy vanilla unit before the `dev-epicness` merge. Because the units were just helmet changes, changing the unit's color also applied the changes to the vanilla unit.

![image](https://github.com/user-attachments/assets/df57fe29-f61f-4b76-b1c6-1e93d0c05dc4)

However, this texture glitch existed even before the fork was made public. As I was just messing around with `groupaitweakdata.lua`, I discovered a texture inconsistency from the vanilla ZEAL Light.

![image](https://github.com/user-attachments/assets/ff8559ba-8246-4acd-93b5-36bbe36dee04)

Thankfully, you can use this [texture port](https://modworkshop.net/mod/41711) from Streamlined Heisting for the ZEALs. Just make sure you turn off the ZEAL Medic option.

Every other option I tried always results the textures being messed up or the game crashing from trying to delete files from a redesign mod. And because I didn't want to be left with broken textures whenever I play on my fork, the 2nd branch which is a back-port commit before the merge was made.

There was a recent change to normal dev branch that made most of the non America heists playable again except for the zombies.

### TL;DR: Look at the pics.