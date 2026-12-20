# Auto Perfect World

A mod for FFTA DE-ReBuild. Each new region goes by itself to a chosen place on the world map, so that the clan finds the best treasures
without a guide.

**This is a beta.** If something goes wrong, please open an issue.

**It needs the [FFTA DE-ReBuild](https://github.com/DragonautMk/FFTA-DE-ReBuild/releases) release after 1.3.0**, which is not out yet. 1.3.0 skips it
and asks for an update of the game.

## What changes

The game still tells you which region the clan got. Press A, and the region goes to its place.

The places bring these eleven items: **Galmia Shoes, Gastra Bow, Genji Armlets, Materia Blade, Mindu Gem, Ribbon, Rubber Suit, Sage Robe, Tiara,
Vajra and Zeus Mace**. Other places give a treasure at random, as in the original.

To take a treasure, go to the place that shakes and choose **Treasure Hunt**.

## Where the regions go

In the order of the story. Ozmonfield, Jagd Ahli and Jagd Helje come from side missions: you get the eleven items even if you do those late.
The last column tells what each region brings, and where to look for it.

| Region | [Place](https://github.com/DragonautMk/FFTA-DE-ReBuild/blob/decomp/docs/asset_pack.md#places-of-the-map) | Treasures |
|---|---|---|
| Sprohm | 14 |  |
| Lutia Pass | 15 | Red Boots (Lutia Pass) |
| Nubswood | 24 |  |
| Eluut Sands | 2 |  |
| Ulei River | 3 |  |
| Cadoan | 26 | **Rubber Suit** (Lutia Pass) |
| Aisenfield | 19 |  |
| Roda Volcano | 25 | Adamantite (Cadoan) |
| Koringwood | 27 | **Materia Blade** (Roda Volcano) |
| Salikawood | 7 |  |
| Nargai Cave | 21 | Telaq Flower (Nargai Cave) |
| Baguba Port | 16 | **Ribbon** (Lutia Pass) |
| Jagd Dorsa | 6 |  |
| Kudik Peaks | 11 | **Tiara** (Cadoan) |
| Jeraw Sands | 5 | Ruby Earring (Ulei River) |
| Muscadet | 13 | Red Boots (Kudik Peaks) |
| Uladon Bog | 4 | Ruby Earring (Uladon Bog), Scarab (Eluut Sands) |
| Gotor Sands | 1 | **Galmia Shoes** (Ulei River) |
| Jagd Ahli | 29 | **Genji Armlets** (Jeraw Sands), Zodiac Ore (Salikawood) |
| Delia Dunes | 30 | **Mindu Gem** (Ulei River) |
| Ozmonfield | 23 | **Zeus Mace** (Cyril), **Gastra Bow** (Nargai Cave) |
| Materiwood | 8 |  |
| Tubola Cave | 17 | Leestone (Giza Plains) |
| Jagd Helje | 10 | **Vajra** (Salikawood), Zodiac Ore (Materiwood) |
| Deti Plains | 22 |  |
| Siena Gorge | 12 | **Sage Robe** (Jagd Helje) |

## What stays

- The treasures themselves, the missions and the order in which you get the regions.
- Cyril, Giza Plains, Bervenia Palace and Ambervale, which the game puts on the map by itself.

## Saved games

It is made for a **new game**. In a saved game, the regions already on the map stay where they are and the next ones go to their places, so some
of the eleven items may not appear. If a place is already taken, you choose another one as usual.

## Install

Open **System > Mods** in the game and add this link. Then restart.

```text
https://github.com/DragonautMk/ffta-perfect-world
```

You need your own European copy of the game.

## Works with other mods

It sets `place` of the regions in `data/world_map.json`. It goes well with [Useful Treasures](https://github.com/DragonautMk/ffta-useful-treasures),
which also replaces the random treasures with good ones. A mod that changes the kind of the regions also changes what they bring.

## License

[MIT](LICENSE). It covers the files of this mod, not Final Fantasy Tactics Advance, which belongs to Square Enix.
