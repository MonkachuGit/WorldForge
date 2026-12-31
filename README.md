# WorldForge

**Make realistic fantasy worlds you can open in MagicaVoxel, from whole continents down to single houses.**

WorldForge is a Python program. You run one command, and it builds a map with mountains, rivers, lakes, coasts, climate and wildlife zones. It can also work out where cities would grow, then build the towns, roads, farms and ruins.

The land isn't random noise. WorldForge imitates how real land forms: continents collide, rain wears down mountains, glaciers carve valleys, and rivers find their way to the sea.

**You get:**

- A 3D world as a `.vox` file, for the free voxel editor [MagicaVoxel](https://ephtracy.github.io/)
- Picture maps (`.png`) of the land, biomes, winds, sea currents and best places to live
- A list of the cities, with the reasons each one grew there
- *Optional:* close-up files of any part of the map
- *Optional:* full towns and countryside, where one voxel is 5 feet

---

## Contents

1. [Quick start](#quick-start)
2. [How the zoom levels work](#how-the-zoom-levels-work)
3. [Step by step: from idea to finished world](#step-by-step-from-idea-to-finished-world)
4. [Ready-made world types](#ready-made-world-types)
5. [Changing the settings](#changing-the-settings)
6. [What files you get](#what-files-you-get)
7. [Towns and settlements](#towns-and-settlements)
8. [Using your own buildings](#using-your-own-buildings)
9. [All commands](#all-commands)
10. [Time, memory and disk space](#time-memory-and-disk-space)
11. [Problems and fixes](#problems-and-fixes)
12. [How it works](#how-it-works)
13. [Project files](#project-files)
14. [License](#license)

---

## Quick start

### 1. Install what you need

- **[Python 3](https://www.python.org/downloads/)** (tested with 3.13)
- **[MagicaVoxel](https://ephtracy.github.io/)**, to view the worlds (free, for Windows and Mac)

### 2. Download WorldForge

On the GitHub page, click **Code → Download ZIP**, then unzip it. Keep all the files together in one folder.

### 3. Install the Python add-ons

Open a terminal in the WorldForge folder and run:

```bash
pip install numpy scipy numba
```

| Add-on | Do I need it? |
|---|---|
| `numpy` | Yes, always |
| `scipy` and `numba` | Needed for settlements. Without them, everything else still works, but much more slowly |

### 4. Make a small test world

```bash
python WorldForge.py --preset scout --tiles 1
```

This takes a minute or two. On Mac or Linux, you may need to type `python3` instead of `python`.

### 5. Look at it

- Open **`preview.png`** to see the map from above.
- Open **`NewWorld.vox`** in MagicaVoxel to see it in 3D.

> **⚠️ Don't leave out `--tiles 1` on your first try.** Without it, WorldForge builds a full-size world, which takes about 8 times as long.

> **⚠️ New runs replace old files.** Files are saved in the folder your terminal is in, under the same names each time. Move the ones you want to keep, or run from a new folder.

---

## How the zoom levels work

WorldForge can show the same world at three levels. Each one zooms in on the one before.

| Level | What it shows | Size of one voxel* | How to get it |
|---|---|---|---|
| **World map** | The whole region | 300 m | Every run makes it |
| **Detail files** | One square of the map, closer up | 37.5 m | Add `--detail` |
| **Settlement files** | Streets, houses, fields and docks | 5 feet (1.5 m) | Add `--settlements` |

<sub>*For the first two, this is at the standard size: 600 km wide with 8 × 8 tiles.</sub>

### Three words to know

- **Seed**: the number that decides which planet you get. The same seed with the same settings gives the same world.
- **Tiles**: how many blocks the map is cut into along each side. `--tiles 8` means 8 × 8 = 64 blocks. More tiles show **more detail, not more land**.
- **Span**: how wide the map is, in kilometres. This is what changes **how much land** you see.

---

## Step by step: from idea to finished world

### Step 1: Look at lots of worlds

Scout mode makes many worlds in a row and saves only a small picture of each:

```bash
python WorldForge.py --scout 20 --tiles 1
```

The pictures go in the `scout_previews` folder. Each one is named after its seed, such as `48213377.png`. Use `--scout 0` to keep going until you press **Ctrl+C**.

### Step 2: Build the one you like

Use the number from the picture's name as the seed:

```bash
python WorldForge.py --seed 48213377 --tiles 8 --set write_state=true
```

The last part saves the world in `world_state.npz`, so you can zoom in later without building it again.

If you scouted with a preset or other settings, use the same ones here. Otherwise you'll get a different world. The full map also shows finer detail than the scout picture.

### Step 3: Zoom in (optional)

Open `tile_index.png` to see the name of each tile. Letters go west to east and numbers go north to south, so **A1 is the top-left corner**.

Then make close-ups of the tiles you want from the saved world:

```bash
python WorldForge.py --detail-from world_state.npz --detail C4,D4
```

Use `--detail all` to make every tile. Your world needs at least 2 × 2 tiles for this.

You can also do Steps 2 and 3 in one go. Adding `--detail` to a normal run saves the world for you too:

```bash
python WorldForge.py --seed 48213377 --tiles 8 --detail C4,D4
```

### Step 4: Add towns (optional)

See [Towns and settlements](#towns-and-settlements).

---

## Ready-made world types

Presets are groups of settings for different kinds of world:

```bash
python WorldForge.py --preset archipelago --tiles 1
```

| Preset | What you get | Width |
|---|---|---|
| `default` | The standard settings: a mild coastal region | 600 km |
| `region` | The same, but a little smaller | 500 km |
| `scout` | The same as `default`, with taller hills so small test maps are easier to read | 600 km |
| `continent` | A big slice of a continent with many biomes | 2,600 km |
| `valley` | One group of mountains and its valleys | 70 km |
| `archipelago` | Volcanic islands in a warm sea | 900 km |
| `desert` | A dry basin behind high mountains | 1,100 km |
| `arctic` | A cold coast with glaciers and fjords | 700 km |
| `rainforest` | Hot, wet lowlands with huge rivers | 1,400 km |

---

## Changing the settings

There are two ways to change a setting.

**1. In the command (best for trying things out).** Use `--set name=value` as many times as you like:

```bash
python WorldForge.py --tiles 1 --set target_land_fraction=0.4 --set precip_target_mean_mm=1500
```

**2. In the file (best for lasting changes).** Open `WorldForge.py` and find `class Config:` near the top. Every setting is there, with a note on what it does.

### The best settings to try first

| Setting | What it changes | Standard | Try |
|---|---|---|---|
| `seed` | The whole planet | `55242200` | Any whole number |
| `map_span_km` | How much land you see | `600` | `200` for a small area, `1500` for a big one |
| `center_latitude_deg` | Hot or cold, and wind direction | `44` | `5` tropical, `68` arctic |
| `target_land_fraction` | How much is land, not sea | `0.75` | `0.3` mostly sea |
| `precip_target_mean_mm` | Average yearly rain on land | `780` | `250` dry, `2000` very wet |
| `collision_uplift_m` | How high colliding land pushes up mountains | `2200` | `4000` for taller mountains |
| `erosion_steps` | How worn the land is | `160` | `60` young and sharp, `200` deeply carved |
| `river_min_discharge_m3s` | How big a river must be to be drawn | `5` | `2` for more rivers |
| `ice_cooling_c` | More or less permanent ice | `0` | `2` more, `-2` less |
| `vertical_exaggeration` | How stretched the heights look | `2` | `4` for more dramatic mountains |

---

## What files you get

### Every normal run

| File | What it is |
|---|---|
| `NewWorld.vox` | The 3D world |
| `preview.png` | The map from above |
| `preview_3d.png` | The map from an angle |
| `preview_debug.png` | Height, temperature, rain, rivers and biomes side by side. Useful when something looks odd |
| `biome_map.png`, `biome_legend.txt` | The biomes and what each colour means |
| `wind_spring.png` and the other seasons, `wind_legend.txt` | The winds in each season |
| `current_spring.png` and the other seasons, `current_legend.txt` | The sea currents in each season |
| `living_quality.png`, `living_legend.txt` | The best and worst places to live |
| `cities.txt` | Each city, its size, and why it's there |

### Only in some runs

| File | When | What it is |
|---|---|---|
| `tile_index.png` | With 2 or more tiles | The map with the name of each tile |
| `NewWorld_detail_C4.vox` and `.png` | With `--detail` | A close-up of tile C4 |
| `world_state.npz` | With `--detail`, `--settlements` or `--set write_state=true` | The saved world, used to continue later |
| `settlements_<seed>_<width>km` (a folder) | With `--settlements` | All the town files |

### Hiding layers in MagicaVoxel

The winds, sea currents, living quality and city markers are in the `.vox` file too, each on its own **layer**. **If you see arrows or coloured sheets over your land, hide those layers in MagicaVoxel.**

To leave them out completely:

```bash
python WorldForge.py --tiles 1 --set write_wind=false --set write_currents=false --set write_living=false
```

---

## Towns and settlements

This part turns the predicted cities into real places. It adds streets, houses, markets, walls, castles, harbours, bridges, villages, farms and mines. It also adds fantasy places, such as wizard towers, dragon lairs, goblin camps and haunted houses.

Each settlement file covers **10,000 × 10,000 feet** (about 3 × 3 km).

### Make your first town

Settlements work best on maps about **100 to 400 km** wide. This command makes a small world and only its two best settlement files:

```bash
python WorldForge.py --span-km 100 --tiles 2 --settlements --set settlement_max_files=2
```

> **⚠️ Set a limit at first.** Without `settlement_max_files`, WorldForge can make hundreds of files, or thousands on a big map. Each is about 30 MB.

### Find your way around

Open **`settlement_finder.html`**, inside the `settlements_...` folder, in your web browser. It's a map you can search and zoom. It shows what is in each file and which files have been made.

The same folder has `settlement_places.txt` (a plain list) and `settlement_index.png` (a picture).

> **Tile or settlement file?** Settlement names have a dash. `C4` is a tile of the world map, and `C-04` is a settlement file.

### Choose what gets made

Put your choice after `--settlements`, and keep your other settings the same:

| You type | You get |
|---|---|
| `--settlements` | All towns, plus the files with the best land |
| `--settlements "city 3"` | Every file that city 3 stands in (numbers are in `cities.txt`) |
| `--settlements AB-12,AC-12` | Those exact files |
| `--settlements mine` | Every file with a mine |
| `--settlements all` | Everything. This can be a huge number of files |

### Useful settlement settings

| Setting | What it changes | Standard |
|---|---|---|
| `settlement_density` | How crowded the land is. `0.15` is wild, `1` is as crowded as Europe around the year 1300 | `0.35` |
| `settlement_max_files` | The most files to make. `0` means no limit | `0` |
| `settlement_min_score` | How good the land must be to get a file, from 0 to 100. Higher makes fewer files | `75` |
| `settlement_include` | What gets made even on poor land. Use `towns`, `remote`, or names such as `mine` | `towns` |

You can also switch off any kind of building or place. In `WorldForge.py`, find `settlement_kinds` and change `True` to `False`. For example, turn off the fantasy group for a purely historical world.

### Good to know

- **You can stop and continue.** Press **Ctrl+C**, then run the same command later. Finished files are kept. If you stop while the world itself is still being made, that part starts again.
- **Making more is faster.** The world is saved, so the next run goes straight to the towns.
- **Heights are true to life.** Settlement runs don't stretch the heights, so the world map looks flatter than usual.
- **Some places may be missing.** Not every world has every kind of place. If yours has no wizard tower, for example, WorldForge tells you.
- **Very tall ground is split in two.** The top part goes in a second file ending in `_upper.vox`.
- **Changing settings keeps your old files.** If the seed and width are the same, the earlier folder is renamed to end in `_old1`. Delete it when you no longer need it.

---

## Using your own buildings

The buildings are ordinary `.vox` files in the `settlement_assets` folder. The project comes with **320 models**, sorted into one folder per kind.

**To add a building:** make it in MagicaVoxel and save it in the right folder, such as `settlement_assets/tavern/my_tavern.vox`. WorldForge picks from the folder at random.

**The rules:**

- One voxel is 5 feet, and one storey is about 2 voxels.
- The front door faces the low-Y side.
- Use one object per file, no more than 90 voxels wide or deep.
- The first four colours are replaced to suit the region: walls, timber, roof, and darker roof. Other colours stay, or change to the nearest one in the list.
- Buildings in a subfolder named `arid` are used in hot, dry places.

The colour list and the rules for walls, bridges and boats are in [`settlement_assets/README.txt`](settlement_assets/README.txt).

**To use your changes in files you've already made**, run the same command again with this added:

```bash
--set settlement_remake=true
```

**To get the original buildings back**, run the command below. It replaces any originals you changed, but leaves files with other names alone.

```bash
python make_settlement_assets.py
```

---

## All commands

| Command | What it does |
|---|---|
| `--help` | Shows all the commands |
| `--list-presets` | Shows the ready-made world types |
| `--preset NAME` | Uses a ready-made world type |
| `--seed NUMBER` | Chooses the planet |
| `--tiles NUMBER` | Sets the detail. `1` is a quick test, `8` is full size |
| `--span-km NUMBER` | Sets the width of the map in km |
| `--lat NUMBER` | Sets the latitude, from `-90` to `90` |
| `--center X Y` | Moves to another part of the planet, in km |
| `--out NAME.vox` | Names the 3D file. The pictures keep their usual names |
| `--detail TILES` | Makes close-ups: `all`, or names such as `C4,D4` |
| `--detail-from FILE.npz` | Makes close-ups from a saved world |
| `--living` | Adds living quality and cities (already on as standard) |
| `--settlements [FILES]` | Makes towns, roads and farms |
| `--scout NUMBER` | Makes that many preview pictures. `0` runs until you stop it |
| `--scout-dir FOLDER` | Chooses where scout pictures go |
| `--set NAME=VALUE` | Changes any setting |

**About `--center`:** WorldForge normally moves the map to the nearest good coastline. To stay exactly where you chose, also add `--set auto_coast_window=false`.

---

## Time, memory and disk space

These were measured on a small computer with 2 processor cores and 8 GB of memory. A faster computer should take less time.

| What | Time | Disk space |
|---|---|---|
| Small test world (`--tiles 1`) | About 1.5 minutes | 3 MB |
| One scout picture (`--tiles 1`) | About 1.5 minutes | 0.1 MB |
| Full world (`--tiles 8`) | About 12 minutes | 145 MB |
| 100 km world with 3 towns planned (`--tiles 2`) | About 8.5 minutes | 40 MB |
| Each settlement file after that | About 1.5 minutes | 30 MB |

- **Memory:** The full world used more than 3 GB, and ran fine on a computer with 8 GB.
- **Detail files get big with 8 × 8 tiles.** The notes in the code estimate about 45 seconds, 3.5 GB of memory and 70–90 MB of disk for each one. All 64 need about 5 GB of disk.

---

## Problems and fixes

**It's taking a long time.**
Add `--tiles 1`. The standard is 8 × 8 tiles, and that includes scout mode. Also check that `scipy` and `numba` are installed.

**`No module named 'numpy'`**
Run `pip install numpy scipy numba`. If it still fails, try `python -m pip install numpy scipy numba`.

**`write_settlements needs scipy and numba`**
Run `pip install scipy numba`.

**`python` isn't found.**
Try `python3` instead. On Windows, `py` may also work.

**It can't find `WorldForge.py`.**
Your terminal must be in the WorldForge folder. On Mac and Linux, capital letters matter: type `WorldForge.py`, not `worldforge.py`.

**My small test world looks flat.**
Use `--preset scout`, which makes the hills taller.

**There are arrows or coloured sheets over my world.**
Those are the wind, current and living quality layers. [Here's how to hide them](#hiding-layers-in-magicavoxel).

**It runs out of memory.**
Use fewer tiles. For settlements, you can also add `--set settlement_workers=1`. For detail files, add `--set detail_workers=1`.

**MagicaVoxel struggles with the big file.**
Save each tile as its own file with `--set tile_output=files`.

**I added `--detail` to a settlement run, but got no new close-ups.**
When WorldForge reuses a saved world, it skips that step. Use `--detail-from world_state.npz --detail C4` instead.

---

## How it works

WorldForge builds the land in the order nature would:

1. **Continents.** Plates push together, pull apart and slide past each other. This makes mountains, trenches, rifts and volcanoes.
2. **Erosion.** Rivers cut valleys, slopes slide, and mud and sand build up on low ground.
3. **Sea level.** The sea fills the low land until the right share of the map is dry.
4. **Climate.** Temperature, wind and rain are worked out for the seasons. Mountains block rain, so one side can be green and the other dry.
5. **Glaciers.** Ice carves U-shaped valleys and fjords.
6. **Rivers and lakes.** Rain flows downhill, fills lakes and joins into rivers.
7. **Biomes.** Heat, rain and height decide what grows where, from rainforest to tundra.
8. **Cities.** Farmland, water, harbours and trade routes decide where people settle and how big towns get.
9. **Voxels.** Everything is turned into coloured blocks and saved for MagicaVoxel.

If you turn on settlements, WorldForge then plans the villages, farms and roads, lays out each town street by street, and places the buildings.

The methods come from published research on erosion, climate, glaciers and medieval trade. The notes in the code name the sources. For the full technical story, read the top of `WorldForge.py` and `worldforge_settlements.py`.

---

## Project files

| File or folder | What it does |
|---|---|
| `WorldForge.py` | The main program and all its settings. This is the one you run |
| `worldforge_settlements.py` | Builds towns, roads and farms. The main program uses it for you |
| `make_settlement_assets.py` | Makes the original building models again |
| `settlement_assets/` | The building models |

Keep them all in the same folder.

---

## License

WorldForge is released under the [MIT License](LICENSE). You can use, change and share it, as long as you keep the copyright and license notice.

MagicaVoxel is a separate program by ephtracy and isn't part of this project.
