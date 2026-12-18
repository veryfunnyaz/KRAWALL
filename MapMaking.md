# Map making guide

How to build a map in **Roblox Studio** for our game (a fast arena shooter) so it works when we drop it in. Names, tags, attributes and capital letters must match **exactly**. The game finds objects by these names, and a typo fails silently.

Prop modelling (polycount, parts, pivots, tags) is in [ModelMaking.md](ModelMaking.md); send it along if you model your own props.

> **Most important: set the correct `Material` on every solid part** (section 8). Footstep sounds, sliding, breakable glass and more depend on it. **Never leave a solid part on the default `Plastic`.** A map with wrong materials is sent back.

## 1. What you hand in

One **Model** saved as a `.rbxm` file (in the Explorer, right-click the Model → **Save to File**). The Model's name is the map's name: letters, numbers and `_`, no spaces (example: `Harbor_01`). We put it in `ServerStorage.KrawallMaps`.

**Start from [MapExample/MAP_EXAMPLE.rbxm](MapExample/MAP_EXAMPLE.rbxm)**: it already has the folders, placeholder spawns, weapon spawners, a dispenser and a kill zone, and a disabled `README` script that says how to use them. In Studio: right-click Workspace → **Insert from File**. Delete the `README` script before you save.

Also send:
- a screenshot for the map menu
- a list of every asset you didn't make yourself, with where it came from and its licence
- the original audio files of any sounds of your own (section 10, "Sounds").

Don't put **scripts** inside the map. Maps containing scripts are rejected. If you want special behaviour that this guide doesn't cover, describe it to us.

## 2. Structure

Build the map the normal way in Studio. Organise your building however you like. Only the markers need these folders, with these exact names:

```
Harbor_01 (Model)
├── (your building: any folders and models you like)
├── Spawnpoints        Folder: 1v1 spawns
├── Spawnpoints4Player Folder: 4-player spawns
├── ItemSpawners       Folder: weapon spawners
├── KillZones          Folder: out-of-bounds volumes
└── Props              Folder, optional: doors, pots, barrels, moving platforms...
```

**Everything is Anchored.**

**Tags** are added in Studio: select the object, then Properties → Tags → `+`. **Attributes**: Properties → Attributes → `+`.

## 3. Scale

**1 metre = 2.63 studs.** Players are normal default-size R15 Roblox avatars, so a Roblox rig dropped into your map shows the real scale.

| Player | Studs |
|---|---|
| Standing height | 5.3 |
| Crouching height | 3.3 |
| Sliding height | 2.1 |
| Width (movement) | 2.1 (the arms reach 4 across) |
| Step walked up without jumping | about 0.8 |
| Jump height (calculated; test it in game) | about 2.8 |
| Sprint speed | about 22 per second |
| Steepest walkable slope | 65° |

Players also slide, wall jump and vault, so they get further than a normal Roblox character. Playtest every route.

## 4. Solid parts (most important)

- Anything players should stand on or bump into has **`CanCollide` on** (and `CanQuery` on, the Studio default). Bullets are stopped by it too.
- Decoration players should walk and shoot through has `CanCollide` off and `CanQuery` off.
- **Invisible wall:** a part with `CanCollide` on and `Transparency = 1`.
- What players see should match what they touch. No invisible edges sticking out, no floors that look solid but aren't.
- **MeshParts need care.** Roblox only approximates a mesh's collision shape, and it can **fill a doorway or window with an invisible wall**. For anything with a hole in it (frame, arch, railing, grate), turn the mesh's `CanCollide` off and add invisible Parts for the solid bits, or set `CollisionFidelity = PreciseConvexDecomposition` and check the result.
- Flat, zero-thickness meshes don't collide, and players fall through them.
- No gaps or seams a player can squeeze or slide through. Close every corner.
- No single piece of 2048 studs or more on any axis.

**Check the real collision shapes:** turn on **Studio Settings → Physics → Show Decomposition Geometry**, then walk through every doorway and along every wall.

## 5. Spawn points

Invisible anchored Parts, size `4, 0.4, 4`, `CanCollide` off, `CanTouch` off. In `MAP_EXAMPLE` each one has an orange `Direction` arrow showing where the player will look; rotate the part until it points where you want (the arrow is hidden in game; don't delete it).

| Folder | Tag | How many (our current maps) |
|---|---|---|
| `Spawnpoints` | `KrawallSpawnPoint` | 2 |
| `Spawnpoints4Player` | `KrawallSpawnPoint4` | 4 |

- Attribute `Radius` (number) = `3`.
- Rotate the part so its **front** face is the direction the player looks. Only the left/right rotation counts.
- Put it just above a solid floor, with room for a standing player.
- Names must be unique and numbered (`SpawnPoint01`, `SpawnPoint02`). They're used in name order.
- Spawns shouldn't see each other directly.

## 6. Weapon spawners

Copy the `Weapon_Spawner` model from `MAP_EXAMPLE` (select it, Ctrl+D) into `ItemSpawners` and put the **tag and attributes on the Model**: no invisible part needed. Its pivot is the top of the pad, so drop it with the bottom of the pad on the floor. The weapon spins, so the way it faces doesn't matter. Our current maps have 4 to 27. Each needs solid floor under all of it. A visible pad is solid: players cannot walk through it.

(An invisible anchored Part, size `3, 0.4, 3`, `CanCollide` off, with the same tag and attributes also still works; give it `Type` = `invisible`.)

| Attribute | Type | Meaning |
|---|---|---|
| `Weapons` | string | weapon ids and/or weapon types, separated by commas, for example `Rifles, Snipers, Katana`. One is picked at random each time. Empty or missing = any weapon |
| `Type` | string | `normal`, `floor` or `invisible` (below). Empty or missing = `normal` |
| `Respawn` | number | seconds before it respawns (we mostly use `3`) |

### Spawner types

| `Type` | Pad | Weapon |
|---|---|---|
| `normal` | visible and solid | floats and spins, comes back after it is taken |
| `invisible` | the game hides it and turns its collision off | floats and spins, comes back after it is taken |
| `floor` | the game hides it and turns its collision off | dropped on the floor **once per round**; does not come back until the next round |

A `floor` spawner is a gun somebody left lying there. It drops from just above the spawner's pivot, so put it on flat, solid floor.

This is not the **Weapon dropper** of section 10, which keeps dropping new weapons whether or not the old ones were taken.

**Walls do not block picking up.** A player can grab a weapon through a wall by aiming at it from the other side, so do not put a spawner close behind a thin wall that someone should not reach through.

### Weapon types and IDs

A misspelled ID or type is rejected by our map check. Match settings can override your choice. Types are not case sensitive, and `Sniper` works as well as `Snipers`.

| Type | Weapons in it |
|---|---|
| `Pistols` | `BeamLoad`, `Bender`, `Blister`, `Buccaneer`, `Bumper`, `Crisis`, `Hush`, `Nib`, `Phoenix`, `Pistol`, `Repulsar`, `Revolver`, `Sidekick`, `Torch`, `Torrent`, `Warrant`, `Zapper` |
| `SMGs` | `Buzzsaw`, `Carbon`, `Dispenser`, `Hornet`, `Mortini`, `Quill`, `SMG`, `Sparrow` |
| `Rifles` | `BlankSlate`, `Bubbler`, `Foreman`, `Gamma`, `GammaMk2`, `Havoc`, `Paragon`, `Ranger`, `Timberwolf`, `Warden` |
| `Snipers` | `Elephant`, `Gust`, `Horizon`, `Longshore` |
| `Shotguns` | `Blunder`, `Bulldozer`, `Crow`, `Shotgun`, `Tromblon` |
| `LMGs` | `Heavyweight`, `Minigun` |
| `Launchers` | `Cyst`, `Drummer`, `HandCannon`, `Honker`, `Prophet`, `RocketLauncher`, `Serac` |
| `Grenades` | `Frag`, `ProximityPuck`, `SentrySlab`, `SporePod`, `StunDisc`, `StunStick`, `TripPuck` |
| `Knives` | `Impetus`, `Stylus`, `Talon`, `Twister` |
| `Clubs` | `Baton` |
| `Melee` | `Baton`, `Flamberge`, `Godsword`, `Impetus`, `Katana`, `ReaperPick`, `Spade`, `SqueakyPig`, `Starhammer`, `Stylus`, `Talon`, `Twister` |
| `Special` | `Glaive`, `Propeller` |

Valid IDs:
`Baton, BeamLoad, Bender, BlankSlate, Blister, Blunder, Bubbler, Buccaneer, Bulldozer, Bumper, Buzzsaw, Carbon, Crisis, Crow, Cyst, Dispenser, Drummer, Elephant, Flamberge, Foreman, Frag, Gamma, GammaMk2, Glaive, Godsword, Gust, HandCannon, Havoc, Heavyweight, Honker, Horizon, Hornet, Hush, Impetus, Katana, Longshore, Minigun, Mortini, Nib, Paragon, Phoenix, Pistol, Propeller, Prophet, ProximityPuck, Quill, Ranger, ReaperPick, Repulsar, Revolver, RocketLauncher, SentrySlab, Serac, Shotgun, Sidekick, SMG, Spade, Sparrow, SporePod, SqueakyPig, Starhammer, StunDisc, StunStick, Stylus, Talon, Timberwolf, Torch, Torrent, TripPuck, Tromblon, Twister, Warden, Warrant, Zapper`

| ID | Shown in game |
|---|---|
| `Baton` | baton |
| `BeamLoad` | beam load |
| `Bender` | bender |
| `BlankSlate` | blank slate |
| `Blister` | blister |
| `Blunder` | blunder |
| `Bubbler` | bubbler |
| `Buccaneer` | buccaneer |
| `Bulldozer` | bulldozer |
| `Bumper` | bumper |
| `Buzzsaw` | buzzsaw |
| `Carbon` | carbon |
| `Crisis` | crisis |
| `Crow` | crow |
| `Cyst` | cyst |
| `Dispenser` | dispenser |
| `Drummer` | drummer |
| `Elephant` | elephant |
| `Flamberge` | flamberge |
| `Foreman` | foreman |
| `Frag` | frag |
| `Gamma` | gamma |
| `GammaMk2` | gamma mk2 |
| `Glaive` | glaive |
| `Godsword` | godsword |
| `Gust` | gust |
| `HandCannon` | hand cannon |
| `Havoc` | havoc |
| `Heavyweight` | heavyweight |
| `Honker` | honker |
| `Horizon` | horizon |
| `Hornet` | hornet |
| `Hush` | hush |
| `Impetus` | impetus |
| `Katana` | katana |
| `Longshore` | longshore |
| `Minigun` | minigun |
| `Mortini` | mortini |
| `Nib` | nib |
| `Paragon` | paragon |
| `Phoenix` | phoenix |
| `Pistol` | pistol |
| `Propeller` | propeller |
| `Prophet` | prophet |
| `ProximityPuck` | proximity puck |
| `Quill` | quill |
| `Ranger` | ranger |
| `ReaperPick` | reaper pick |
| `Repulsar` | repulsar |
| `Revolver` | revolver |
| `RocketLauncher` | rocket launcher |
| `SentrySlab` | sentry slab |
| `Serac` | serac |
| `Shotgun` | shotgun |
| `Sidekick` | sidekick |
| `SMG` | smg |
| `Spade` | spade |
| `Sparrow` | sparrow |
| `SporePod` | spore pod |
| `SqueakyPig` | squeaky pig |
| `Starhammer` | starhammer |
| `StunDisc` | stun disc |
| `StunStick` | stun stick |
| `Stylus` | stylus |
| `Talon` | talon |
| `Timberwolf` | timberwolf |
| `Torch` | torch |
| `Torrent` | torrent |
| `TripPuck` | trip puck |
| `Tromblon` | tromblon |
| `Twister` | twister |
| `Warden` | warden |
| `Warrant` | warrant |
| `Zapper` | zapper |

## 7. Kill zones

Players must never fall forever. Put large Parts (`CanCollide` off, tag `Killz`) in `KillZones`, under **every** place a player can fall or leave the map. The game stretches thin ones 400 studs downwards, keeping the top where you put it. So put the **top** where the player should die, and keep it below every playable floor.

**Leave kill zones visible** (`Transparency` 0) while you build, so you can see where they are. The game makes them invisible when it loads the map.

There's also an automatic safety floor 100 studs under your lowest visible part. Don't rely on it. A very large or very low part moves it.

## 8. Materials: how the game knows what a surface is

**Set the Material property on every part, including every `MeshPart` and invisible wall.** The game reads it to decide how the surface sounds and behaves, so a wooden floor left as `Concrete` or `Plastic` sounds and plays wrong. Set it while you build, not at the end: in Explorer, select all the parts made of the same thing and set `Material` once. An invisible wall gets the Material of the thing it stands in for.

| Material | What you get |
|---|---|
| `Glass` (with `CanCollide` on) | **breakable glass**. For a window that must never break, use another material |
| `Wood`, `WoodPlanks` | wood footsteps |
| `Metal`, `CorrodedMetal` | metal pipe footsteps |
| `DiamondPlate` | metal grate footsteps |
| `Grass`, `LeafyGrass` | grass footsteps |
| `Ground`, `Mud` | dirt footsteps |
| `Sand` | sand footsteps, and sliding on sand |
| `Snow` | sliding as on sand |
| `Ice`, `Glacier` | sliding on ice |
| `Pebble` | gravel footsteps |
| `Fabric` | carpet footsteps |
| anything else (`Concrete`, `Brick`, ...) | concrete footsteps, normal sliding |

Pick the Material for what the surface **is**, even if the texture on top changes how it looks.

## 9. Textures, shoot-through walls and ladders

All textures are **PBR** (Color, Normal, Roughness and Metalness maps). **Use only the ones in our texture pack**, which we send you with this guide, so all our maps look consistent. Don't add your own textures or free Toolbox ones. If something you need is missing, ask us.

**Walls, floors and other repeating surfaces: use our custom materials** (`MaterialVariant`).
1. We send you the pack as `TexturePack.rbxm`. In Explorer, right-click **MaterialService** → **Insert from File** and pick it. Keep the variants inside MaterialService (the folder it arrives in is fine). Don't rename or edit them: parts find a variant by its name.
2. Open the **Material Manager** (Window → 3D → Material), select your parts and apply one of our materials.
3. Studio then sets the part's `Material` to the right base material for you. **Don't change `Material` afterwards.** If a surface should sound or behave differently, pick a different material from the pack.
4. **Set the part's `Color` to white** (`255, 255, 255`). The part colour tints the texture, so Studio's default grey makes it darker. Use another colour only when you want a tint.

| Variant | Base Material | Variant | Base Material |
|---|---|---|---|
| `ConcreteSmooth` | Concrete | `RockCliff` | Rock |
| `ConcreteStained` | Concrete | `CrackedLavaFlow` | CrackedLava |
| `PlasterWhite` | Plaster | `CrackedLavaCrust` | CrackedLava |
| `BrickRed` | Brick | `CrackedLavaBright` | CrackedLava |
| `CeramicTilesChecker` | CeramicTiles | `BasaltDark` | Basalt |
| `WoodPlanksOld` | WoodPlanks | `SlateLayered` | Slate |
| `WoodPlanksFloor` | WoodPlanks | `GraniteGrey` | Granite |
| `WoodFine` | Wood | `MarbleWhite` | Marble |
| `MetalSteel` | Metal | `MarbleBlack` | Marble |
| `CorrodedMetalRust` | CorrodedMetal | `CobblestoneOld` | Cobblestone |
| `DiamondPlateSteel` | DiamondPlate | `PavementSetts` | Pavement |
| `SandBeach` | Sand | `LimestoneBlocks` | Limestone |
| `GrassLawn` | Grass | `SandstoneTiles` | Sandstone |
| `GroundDirt` | Ground | `MudRocky` | Mud |
| `SnowFresh` | Snow | `GroundWoodchips` | Ground |
| `IceClear` | Ice | `GlacierDeep` | Glacier |
| `PebbleGravel` | Pebble | `MetalPlatesDark` | Metal |
| `FabricCarpet` | Fabric | `CeramicTilesBlue` | CeramicTiles |
| `AsphaltRoad` | Asphalt | `WoodDark` | Wood |

**Lava** (`CrackedLavaFlow`, `CrackedLavaCrust`, `CrackedLavaBright`) glows where the texture is molten, but it does not light the room or hurt anyone. Add a light if you want it to tint its surroundings, and a kill zone (section 7) if touching it should kill.

**Glass** has no variant: use the built-in `Glass` material with some `Transparency`.

Don't use **material overrides** (they change every part with that base material).

**One specific model with its own UV layout** (a prop mesh) uses a `SurfaceAppearance` instead. The pack has none, so ask us before you texture your own mesh. A `SurfaceAppearance` does **not** set `Material`, so **set the MeshPart's `Material` yourself** (section 8).

**Bullets pass through, players don't** (fences, grates): `CanCollide` on, tag `ShootThrough`.

**Ladders:** an invisible box covering the climbable area, `CanCollide` off, tag `Ladder`, attribute `LadderSound` = `Metal` or `Chain`. The rungs players see are decoration (`CanCollide` and `CanQuery` off).
- **Put a solid wall right behind the ladder, all the way from the bottom to the ledge.** Players climb by walking into it. With only a thin platform at the top and air below, they walk under it and don't get up.
- Make the box stick out about 2 studs in front of that wall and reach **at least 3 studs above** the ledge, so players can step off at the top.

## 10. Interactive objects (optional)

How each of these must be built (parts, pivots) is in [ModelMaking.md section 6](ModelMaking.md#6-interactive-props). Tag the part that gets shot, not just the Model around it.

All distances and forces in this table's attributes are in metres unless it says studs. Trigger zones have `CanCollide` off. You can leave them visible while you build (kill zones, ladder boxes, teleporters and the dropper too): the game hides them. A folder called `Guides` is deleted when the map loads, so use it for your own previews and notes.

| Object | Tag | Attributes |
|---|---|---|
| Door (Part or Model; **pivot at the hinge**) | `KrawallDoor` | `MaxRotation` 105, `OpenTime` 0.33, `Cooldown` 0.1, `Prompt` "open door", `ClosePrompt` "close door" |
| One-hit pot | `KrawallPot` | none |
| Breakable | `KrawallBreakable` | `Hits` (default 3) |
| Piece that gets shot off | `KrawallDetachable` | `DetachForce` (studs per second, default 30) |
| Barrel you can grab and throw (one part, in `Props`) | `PhysicsProp` | optional `Prompt` ("barrel"), `Mass` 1, `Damage` 1, `LaunchForce` 25 |
| Fan, spinning decoration (`CanCollide` off) | `KrawallSpin` | `SpinAxis` (Vector3), `SpinSpeed` (degrees per second) |
| Launch pad (one push) | `ImpulseZone` | `Force` (Vector3, m/s) |
| Constant push | `ForceZone` | `Force` (Vector3, m/s²) |
| Gravity change | `GravityZone` | `GravityMultiplier` |
| Wall jump refill | `WallJumpZone` | `ResetAllWallJumps` (true), `WallJumpsToAdd` (1) |
| Teleporter | `Teleporter` | ObjectValue child `TeleportPoint` pointing to a Part; `PropulsionPower` (10), `PropulsionDecel` (8). See the note below |
| Moving platform | `MovingPlatform` **and** `KrawallAnimated` | `AnimKeys`: text `[[seconds,x,y,z],...]`, offsets from the start position **in studs**, along the world axes; `AnimLength` (seconds); `AnimLoop` (boolean; **false** = plays once and stays at the last position); `DoesEject` (boolean) |
| Weapon dispenser (player interacts) | `KrawallItemDispenser` | `Weapons` as in section 6 (ids and types), optional `Eject` (Vector3, world direction the weapon is thrown in); at least 6 studs tall (players have to look straight at it) |
| Weapon dropper | `KrawallWeaponDropper` | `Weapons` (section 6), `Respawn`. See the note below |

**Teleporter directions.** Turn the teleporter so its **front** face looks towards where players walk in from. Turn the `TeleportPoint` part so its **front** face looks the way they should come out: they are pushed that way. Never point it back into a teleporter, or players loop forever. Put the `TeleportPoint` just above a solid floor.

**Moving platforms** go back to where you placed them before every take, and start moving when the take starts. To lower a platform 20 studs over 10 seconds and leave it there: `AnimKeys` = `[[0,0,0,0],[10,0,-20,0]]`, `AnimLength` = 10, `AnimLoop` = false. A looping one needs a last key equal to the first.

**Weapon dropper.** It drops a new weapon every `Respawn` seconds (3 if not set) whether or not the last one was picked up, so weapons pile up until the next round. Use a long `Respawn`, such as `15`.

### Sounds

Sound is what makes a map feel like a place. Add **one background sound**, and then **give a sound to every object that would make noise**: a radio, a TV, a buzzing lamp, a fan, dripping pipes, a toilet.

**Already automatic, do not add these:** footsteps (they follow each part's `Material`), breaking glass and pots, barrel hits and the weapon dispenser's hum.

**You do not have to type anything.** The `Ambience` folder of `MAP_EXAMPLE.rbxm` has four ready sounds with every setting filled in:

| Part | What it is | Heard |
|---|---|---|
| `Sound_Background` | wind (invisible) | everywhere |
| `Sound_Radio` | radio static (box) | near the radio |
| `Sound_TV` | TV static (screen) | near the TV |
| `Sound_Lamp` | buzzing light (invisible) | near the lamp |

1. Copy the one you want (Ctrl+D) and move it onto your object. The radio and TV boxes are only stand-ins: either use them as they are, or set `Transparency` to 1, turn `CanCollide` and `CanQuery` off and put them inside your own model.
2. To play something else, change only `Clip` (Properties > Attributes) to a name from the lists below.
3. Delete the ones you do not need. Anywhere in your map works, the folder is just to keep them tidy.

A sound stays with its Part, so a radio on a moving platform is heard moving.

**Background clips**

| `Clip` | Sound |
|---|---|
| `wind_ldfest` | open wind, for arenas |
| `wind_city` | wind over a town |
| `small_wind` | light wind, open empty places |
| `WindBlowing_00` | gusting wind, corridors and yards |
| `creepy_wind` | eerie wind, dark maps |
| `CityHum_00` | distant city hum |
| `GardenAmbiance00` | garden, parks |
| `Cave_Ambiance_00` | cave, underground |
| `rain` | rain |
| `Ocean_Waves_Rocks_00` | waves on rocks |

**Object clips**

| `Clip` | Put it on |
|---|---|
| `Canliferous_Radio_Static` | radio, speaker, walkie-talkie |
| `TVNoise00` | TV, monitor |
| `FluorescentLight_00` | tube lights, lamps |
| `Sound_ElectricHumming_01` | fuse boxes, generators, machines |
| `VentFan_Loop_00` | fans, air vents |
| `AC1`, `BigAC` | air conditioners, small and large |
| `WaterCanal` | canal, drain, stream |
| `Canalisations` | pipes |
| `Toilet00`, `Toilet01` | toilets, washrooms |
| `MetalSqueak_Cranes00` | cranes, hanging chains, rusty metal |
| `TrainRide_00` | trains, rails |
| `Ocean_Waves_Rocks_00` | a shoreline on one side of the map |

**Your own sound.** Send us the original file (`.wav`, `.mp3` or `.ogg`) with your map, write the file name without the ending in `Clip` (file `old_radio_song.wav` gives `old_radio_song`), and tell us. It stays silent until we have added it to the game. It must be your own or free to reuse: no commercial songs, nothing taken from other games or films, no real person's voice without their permission, no adverts, links or contact details. Short loops that restart without a click work best.

**Changing how it sounds** (only if you want to):

| Attribute | What it does |
|---|---|
| `Loop` | keep it true, otherwise it plays once when the map loads |
| `Spatial` | true: comes from the Part. false: heard everywhere |
| `Volume` | 0 to 1 |
| `Pitch` | 1 is normal, lower is deeper and slower |
| `Min` | full volume up to this distance, in metres |
| `Max` | how far it carries, in metres |
| `Linear` | true: fades evenly from `Min` to `Max` |

Keep object sounds quiet and short range: players listen for footsteps.

## 11. Parkour time attack (only if we ask for it)

Invisible trigger boxes in a `TimeAttack` folder, each with a `Course` attribute (text, same for the whole course):

| Tag | Extra |
|---|---|
| `KrawallTimeStart` | rotate it to the direction a restarted player should face |
| `KrawallTimeCheckpoint` | `Order` (number: 1, 2, 3...) |
| `KrawallTimeFinish` | |
| `KrawallTimeShowUI` | shows the course info card |

## 12. Lighting and sky

Don't edit the `Lighting` service: your changes won't come with the Model. Set **attributes on the map Model**. Colours here are **Vector3 values from 0 to 1**, not Color3.

| Attribute | Type | Meaning |
|---|---|---|
| `SunClockTime`, `SunLatitude` | number | sun position (set both) |
| `SunColor` | Vector3 | |
| `SunIntensity` | number | 1 is normal |
| `AmbientEquator` | Vector3 | ambient colour (the game brightens it) |
| `Fog` | boolean | with `FogColor` (Vector3), `FogStart`, `FogEnd` |
| `SkyName` | string | `AllSky_Overcast4_Low`, `Cedar Bridge`, `Day Sun High StormyCumulus 1`, `Day Sun Mid SimpleCloudLayer`, `Epic_BrightIncomingStorm`, `Haze_WarmRainCloudsOnHorizon` or `Night Skyglow crepuscularstyle` |
| `LightExposure` | number | optional brightness fix |
| `LightBrightness`, `LightAmbient` | number | optional overrides |

For lamps, use PointLights and SpotLights as usual. Keep `Range` at 60 or less, `Shadows` off (section 13), and no more than 100 lights.

## 13. Performance budget

The game runs on phones and consoles too.

- At most **1,500 parts** per map. Most of our maps have 200 to 1,100.
- **Triangles per prop:** small (pot, sign) **800** or fewer, medium (door, barrel, machine) **3,000** or fewer, large set piece **6,000** or fewer. Keep everything low-poly and flat shaded like our weapons ([ModelMaking.md section 3](ModelMaking.md#3-polycount-and-style-read-this-before-you-model)). A building shell can be split into several meshes, each 6,000 or fewer. (Roblox's hard limit is 20,000 per mesh.)
- At most **400 different meshes**. Every different mesh is a download before the map can be shown, so reuse them.
- At most **4 lights with `Shadows` on** (the default is off) and **30 particle emitters**.
- Textures **1024×1024 or smaller** (every PBR map). Reuse them.
- Keep the whole playable map and its scenery under 2,000 studs across.
- Use `CollisionFidelity = Box` on decoration meshes that have `CanCollide` off.

## 14. Content rules (a break means rejection)

Roblox moderates the account that uploads, so one bad image can get us punished.

**Not allowed anywhere** (models, textures, decals, signs, names, hidden or tiny details):
- links, web addresses, QR codes, social media names, contact details, "join my..." text
- real brands, logos, company or sponsor names, uniforms with branding
- real people's faces or likenesses
- alcohol, bottles of drink, drugs, pills, syringes, tobacco, cigarettes, cigars, pipes
- explosives or bomb-making props, weapon-making instructions or workbenches
- gore, blood splatter, body parts
- sexual or ambiguous shapes
- real hate or political symbols

**Rights:** use only your own work or assets whose licence allows use in our commercial game. No ripped or "free" assets copied from other games, including the free Toolbox unless we approve each one. By delivering, you confirm you can give us the rights, as set out in your work agreement.

**Your own meshes** (and any texture we agree to add to the pack): send us the original files before you upload them, so we can check them against these rules. Tell us every asset ID your map uses and whose account owns it. Look at every texture at full size: watermarks and small logos are easy to miss.

## 15. Test before handing in

You can test with a normal Roblox character. Weapons, ladders, zones and our movement only work in our game, so we run our own checks, test those, and send you notes.

- [ ] **Every solid part has the correct Material**, and none is left on `Plastic` (section 8). To check: walk over every floor and look at every wall, window and prop
- [ ] Names, folders, tags and attributes match this guide exactly
- [ ] Everything is Anchored; no scripts inside the Model
- [ ] With Show Decomposition Geometry on, every doorway and window is open and no collision sticks out past what you see
- [ ] 2 spawns in `Spawnpoints` and 4 in `Spawnpoints4Player`, each on a floor, facing the right way
- [ ] Every weapon spawner has floor under it, and its `Weapons` text is empty or only uses valid IDs and types
- [ ] You walked every edge, corner and seam and never got stuck, got out or fell through
- [ ] Every fall off the map reaches a kill zone
- [ ] Part, triangle, texture and light limits are met
- [ ] Content rules checked, asset and licence list attached
