# Ship parts

Every part except the single rocket comes twice: `<id>.gltf` for the refit, close to the camera, and `<id>_ship.gltf` for ships. Both have the same size, origin and nodes, so one can take the place of the other. Geometry (`.bin`) and textures (`.webp`) lie beside them as separate files.

The files are made by the scripts in `art/parts`. Do not edit them by hand:

```
node art/parts/build.mjs smasher            both versions of one part, or of all parts without a name
node art/parts/build.mjs smasher --ship     only the version for ships (--fine: only the one for the refit)
node art/parts/build.mjs smasher --photos <folder>
```

## Axes and origin

Metres, y up.

- **Guns:** the origin lies on the deck between the wheels, the barrel points along +x.
  - `barrel` has its origin on the trunnions. Turn it about z to raise the muzzle.
  - `carriage` holds everything that stays still, with the chain below the muzzle.
  - `wheels` holds `wheels_1` to `wheels_4`, each with its origin on its axle. Turn each of them about z.
- **Weapons from the gunsmith:** a number behind the name of a weapon is the step he has brought it to, so `longGun3` is `longGun` in step 3. Every step has the size, origin, nodes, mouth and wheel places of the first one. The script of the weapon builds all of its steps. A step without a model shows the one below it.
- **Bow chaser:** `chasers` holds one gun, and a ship has two of them. It has the nodes of the other guns. The barrel lies level at 1.05 above the deck, so that it fires over the rail, and its mouth is 1.49 ahead of the origin.
- **Mortar and rocket rack:** the origin lies on the deck in the middle of the frame, the muzzle points along +x.
  - `barrel` is the barrel of the mortar, or the crate of the rack. Its origin is on the trunnions, 0.86 above the deck. It is saved at the angle at which the game fires: `rotation.z` is 0.98 for the mortar and 0.80 for the rack, and 0 is level. Set it anywhere from 0.61 to 1.22 (35 to 70 degrees) and it stays clear of the cheeks and the base. The rack in steps 2 and 3 has longer sticks, which clear the base only up to 0.85.
  - `carriage` holds the base of planks and both cheeks.
  - `bed` is the raised frame of timber on the deck. Hide it where the piece stands somewhere else. The bench does, so in steps 2 and 3 the bed of the first file is as light as the one for the ships.
  - `rocket` is a child of `barrel` and holds `rocket_1` to `rocket_12`, port to starboard and the top row first. Hide a rocket when it leaves, and its hole in the crate is empty.
- **Wheels:** the origin lies in the middle of the hub, 1.15 above the deck. The axle runs along z, the captain stands on the side of -z and the stand is on the side of +z.
  - `wheel` turns about z. At rest its marked spoke points straight up.
  - `stand` holds the brackets, the drum and the tiller rope, and does not turn. Its sills are 0.96 wide and lie on the deck. The middles of its brackets are 0.32 and 0.98 ahead of the hub, and the end of the axle is 1.11 ahead. Hide it where the wheel hangs on ropes.
  - All four wheels have the same hub height and the same stand, so one can take the place of another.
  - The twin wheel has its origin in the hub of the wheel nearer to the captain. The second one is 1.30 ahead, on the far side of the stand. Both are children of `wheel` (`helm_1` and `helm_2`, which share one mesh), and so is the drum with its rope. Turning `wheel` turns all of it.
- **Figureheads:** the origin lies where the foot of the trunk meets the stem. The figure looks along +z.
  - `figure` is all of it. It leans ahead when you turn it about x.
  - All of it is weathered, with grime in the hollows and bright ridges. The version for ships has half as much, or the figure would vanish on the shaded side of the bow.
  - `lampbearer` also has `lamp`, a child of the part with its origin in the middle of the glass. The glass has a second material that glows by itself, and a light belongs at that place.
- **Single rocket:** `rocket.gltf` is for the flight and has only the light version. It flies along +x, with its origin in the middle, its tail 0.40 behind that and the end of its stick 0.70.

## Materials

One material for each file, except `lampbearer`, whose glass has a second one that glows. `_color` is the colour, `_normal` the normal map, `_orm` holds occlusion in red, roughness in green and metal in blue. 2048 pixels for the refit, 1024 for ships, 512 for the single rocket. The files for the refit are packed with `KHR_mesh_quantization`, which GLTFLoader reads by itself. The files for ships are not, so that their geometry can be merged.

## Parts

| Part | Length x height x width | Triangles, refit | Triangles, ship |
| --- | --- | --- | --- |
| `smasher` | 2.07 x 0.90 x 1.18 | 60,816 | 3,944 |
| `smasher2` | 2.07 x 0.90 x 1.18 | 66,168 | 4,160 |
| `smasher3` | 2.07 x 0.90 x 1.18 | 67,460 | 3,844 |
| `longGun` | 2.64 x 0.78 x 0.99 | 62,104 | 4,236 |
| `longGun2` | 2.64 x 0.78 x 0.99 | 68,200 | 4,476 |
| `longGun3` | 2.64 x 0.78 x 0.99 | 67,488 | 4,100 |
| `chainGun` | 2.34 x 0.66 x 1.15 | 62,804 | 4,050 |
| `chainGun2` | 2.35 x 0.66 x 1.15 | 72,188 | 4,994 |
| `chainGun3` | 2.35 x 0.66 x 1.15 | 74,716 | 4,504 |
| `mortar` | 2.01 x 1.76 x 1.42 | 84,380 | 6,522 |
| `mortar2` | 2.01 x 1.76 x 1.42 | 93,110 | 7,670 |
| `mortar3` | 2.01 x 1.76 x 1.42 | 96,674 | 7,478 |
| `rocketRack` | 2.01 x 1.57 x 1.42 | 89,724 | 9,327 |
| `rocketRack2` | 2.01 x 1.64 x 1.42 | 82,180 | 9,383 |
| `rocketRack3` | 2.01 x 1.64 x 1.42 | 84,700 | 9,311 |
| `rocket` | 1.40 x 0.09 x 0.09 | | 356 |
| `oak` | 1.25 x 2.05 x 1.80 | 86,365 | 7,368 |
| `brass` | 1.25 x 2.05 x 1.72 | 75,465 | 6,876 |
| `antler` | 1.30 x 2.08 x 1.82 | 91,329 | 7,548 |
| `twin` | 1.55 x 2.05 x 1.80 | 133,095 | 10,600 |
| `chasers` | 2.03 x 1.25 x 0.74 | 51,091 | 2,772 |
| `chasers2` | 2.03 x 1.25 x 0.74 | 59,007 | 3,280 |
| `chasers3` | 2.03 x 1.25 x 0.74 | 66,163 | 3,264 |
| `tern` | 1.75 x 1.75 x 0.98 | 50,040 | 3,628 |
| `scroll` | 1.13 x 1.42 x 0.39 | 40,680 | 3,038 |
| `heron` | 1.69 x 1.90 x 0.86 | 52,916 | 3,886 |
| `lampbearer` | 1.23 x 1.75 x 0.54 | 62,900 | 3,038 |
| `eel` | 1.36 x 1.75 x 0.79 | 26,576 | 2,532 |
