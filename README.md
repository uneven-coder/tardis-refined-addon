# TARDIS Refined addon (trhelm)

An addon for [TARDIS Refined](https://modrinth.com/mod/tardis-refined) that makes flying the TARDIS together more
immersive. It's made for a modpack I play with friends, so it's built around what we use.

Minecraft 1.20.1, Forge 47.

![The helm during a short flight](assets/helm.gif)

## What it does

**A helm in shell view.** When you look at the TARDIS from outside, you get a console along the bottom of the screen: a
speed lever, pull brake, door wheel, lock, fuel, and the time rotor in the middle. The machinery wakes up as you speed up.

**A destination you can dial in.** Scroll a single digit, or click to type a coordinate. The drum underneath picks the
dimension.

![Setting the coordinates and the dimension](assets/destination.gif)

**A flight you can watch.** The TARDIS takes off, travels, breaks through a rift into the vortex and comes out near its
destination. Friends nearby see the rifts and the landing from outside.

![The rift, shown over a test pattern](assets/rift.gif)

The rift has no texture of its own. It is simulated glass that bends whatever is behind it, shown here over a test
pattern. Or pick the crystal geode instead, under **RIFT** on the TARDIS's monitor, next to its shell and vortex:

![The crystal geode rift, shown over a test pattern](assets/rift-crystal.gif)

**A sonic that does things.** Hold **Left Alt** with any screwdriver in your hand, point at a function and let go.

![The sonic's first wheel, and the one for a TARDIS](assets/sonic.png)

- **Interact** from up to 16 blocks away: open doors (iron ones too), work levers and buttons, shatter glass, set off TNT
  and creepers, switch lamps, grow plants.
- **Scan** a creature, a block and what is in it, the ores around you, or the way to the nearest Root Plant and zeiton.
- **TARDIS:** call it, fly it to a saved stop, work its door, lock, brake and refuelling, or watch it from outside. With
  more than one, you pick from a list sorted by distance.
- **ME network:** right-click an AE2 Wireless Access Point to link it, then open a crafting terminal from any dimension.
- **Build:** click two corners of an Astral Manipulator pattern, without needing the Manipulator.

The middle of the wheel puts the current function away. There are six more screwdriver designs to make at a smithing
table, which all do the same things. Two of them move in use: the echo's veins pulse and the cane's crystal rises.

**One of them is an energy can** (from 0.6.0). Swap a screwdriver's design with an amethyst shard and sugar. It comes
apart to work, sulks when there is nothing to work on, and fidgets while you hold it.

![The can while held, in use, and with nothing to use it on](assets/sonic-can.gif)

It has a chameleon circuit: pick one of seven flavours on the wheel, each with its own label, drink and sound.

![Choosing each of the seven flavours](assets/sonic-can-flavours.gif)

**Your TARDIS comes when called.** `/tardis_refined summon` works without op, for a TARDIS you own or hold a key to, and
calling it with the key no longer uses the key up. Whoever cuts a new TARDIS open owns it. One without an owner goes to
the first person who opens the sonic's wheel inside it.

**Your base comes with you.** Run an ME cable to the inside of the door and land with another touching the shell, and the
two AE2 networks are one until you take off. Only one of them can have a controller.

**Xaero's maps.** Right-click the world map to send the TARDIS there, and see where it is. Optional.

## Installing

1. Get `trhelm-x.y.z.jar` from the [latest release](https://github.com/uneven-coder/tardis-refined-addon/releases/latest).
2. Put it in the `mods` folder, **on the server and on every player's game**.

You also need TARDIS Refined 2.1.7 or newer. Applied Energistics 2 and Xaero's maps are optional.

## It updates your whole modpack

This is a mod for a group of friends, so everyone has to be on the same versions. It comes with a second mod, **Pack
Sync**, which follows [the pack](https://github.com/uneven-coder/tardis-refined-addon/releases/tag/pack) published here:

- It updates the mods you have, **and adds the ones you're missing**, including mods other than this one.
- It adds our server to your multiplayer list, once.
- It downloads while you play, and the new versions are used **from the next start**. The title screen tells you when.

If that isn't what you want, don't install this. To keep a single mod out, rename its jar so it ends in `.disabled`.

It contacts GitHub for the list, downloads from there, Modrinth and FTB's own server, and checks every file's checksum.

## Credits

TARDIS Refined is by its own authors, and this addon isn't affiliated with them. The time rotor and instrument panels on
the helm, and the pictures on the sonic's wheel, are drawn from the models in your own game. None of those files are
included in the mod.
