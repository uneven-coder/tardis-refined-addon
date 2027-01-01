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
pattern.

**Xaero's maps.** Right-click the world map to send the TARDIS there, and see where it is. Optional.

## Installing

1. Get `trhelm-x.y.z.jar` from the [latest release](https://github.com/uneven-coder/tardis-refined-addon/releases/latest).
2. Put it in the `mods` folder, **on the server and on every player's game**.

You also need TARDIS Refined 2.1.7 or newer.

## It updates itself

This is a mod for a group of friends, so everyone has to be on the same version. Each time the game or server starts, it
checks the releases here, and downloads a newer version if there is one. **The new version is used from the next
start**, and the game asks you to restart when one is ready. There is no setting to turn this off.

It only contacts GitHub, only downloads from this repository, and checks the file's checksum before using it.

## Credits

TARDIS Refined is by its own authors, and this addon isn't affiliated with them. The time rotor and instrument panels on
the helm are drawn from their console using the copy in your own game. None of their files are included here.
