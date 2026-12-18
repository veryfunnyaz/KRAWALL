# Making props for KRAWALL maps

This is for a 3D modeller who makes **props**: doors, pots, barrels, windows, machines, fans, platforms and scenery.
For weapons read [WeaponMaking.md](WeaponMaking.md); for weapon paint jobs, [SkinMaking.md](SkinMaking.md).

Tags, part names, attributes and capital letters must match **exactly**. The game finds things by these names, and a typo
fails silently.

**Tags** are added in Studio: select the object, then Properties → Tags → `+`. **Attributes**: Properties → Attributes → `+`.

## 1. What you hand in

- One **Model** per prop, saved as `.rbxm` (right-click → **Save to File**). The Model's name: letters, numbers and `_`.
- The source file (`.blend` or `.fbx`) and **every texture, before you upload anything**, so we can check them (section 8).
- A side view and a three-quarter view picture, next to a default R15 rig for scale.
- The triangle count of each prop.
- A list of every outside asset, with its source and licence, and every asset ID your prop uses and whose account owns it.

No scripts inside a prop.

## 2. Scale and direction

- **1 metre = 2.63 studs.** A standing player (default R15 avatar) is **5.3 studs** tall, 3.3 crouching.
- In Studio, **Y is up**. Where a prop has a front (door, machine), its front faces the **-Z** direction of its pivot
  (the part's front face).
- Check the size in Studio next to an R15 rig. An import that comes in at the wrong scale is sent back.

## 3. Polycount and style (read this before you model)

Props must look like they belong with our weapons: **low-poly, flat shaded, clear silhouette, simple surfaces.**

Our 74 weapons, as a reference: half have **1,200 triangles or fewer**, nine in ten have **under 3,000**, and the most
detailed one has about **6,000**. A prop must not be more detailed than the gun the player holds in front of it.

| Prop size | Examples | Triangles, whole prop (all parts, collision copies not counted) |
|---|---|---|
| Small | pot, sign, lamp, small clutter | **800 or fewer** |
| Medium | door, barrel, crate, vending machine, fan | **3,000 or fewer** |
| Large set piece | vehicle, crane, statue | **6,000 or fewer** |

These are limits, not targets. For comparison, our current pots are about 400 to 600, the barrel about 1,200 and the weapon
dispenser about 1,000. A prop over its limit is sent back. (Roblox's own limit of 20,000 per mesh is far above ours.)

- Flat shading with hard edges. No smooth high-detail sculpts, no bevels or screws too small to see.
- Put detail in the shape and in flat colour. No photo textures or photo-scanned models.
- Reuse the same mesh for repeats: every different mesh is a download before the map can be shown.
- No hidden geometry: delete faces nobody can ever see inside other pieces.

## 4. Meshes and collision

- Closed, solid pieces. No zero-thickness faces that players can touch: Roblox cannot collide with them and players fall
  through.
- Roblox only approximates a mesh's collision shape, and it can **fill a hole** (frame, arch, railing) with an invisible wall.
  Either set `CollisionFidelity = PreciseConvexDecomposition` and check it, or turn the visible mesh's `CanCollide` off and
  add an invisible solid copy named `<mesh name>__col` (or a few plain invisible Parts). The copy has `Transparency = 1`,
  `CanCollide` on and the same `Material`.
- Check with **Studio Settings → Physics → Show Decomposition Geometry**.
- **Solid:** `CanCollide` and `CanQuery` on (bullets stop on it). **Decoration:** both off, `CollisionFidelity = Box`.
- Everything is **Anchored**.
- No piece of 2048 studs or more on any axis.

## 5. Textures and Material

- A prop with its own UV layout uses a `SurfaceAppearance` (Color, Normal, Roughness, Metalness), **1024 × 1024 or
  smaller**. **Agree your textures with us first.** Several props sharing one texture atlas is best.
- Repeating surfaces (a plank wall, a concrete block) use our texture pack instead: see
  [MapMaking.md section 9](MapMaking.md#9-textures-shoot-through-walls-and-ladders).
- **Set the `Material` of every part, even with a `SurfaceAppearance`.** The game reads `Material` for footsteps and
  sliding. Never leave a solid part on `Plastic`. The list is in [MapMaking.md section 8](MapMaking.md#8-materials-how-the-game-knows-what-a-surface-is).
- `Material = Glass` on a solid part makes it **breakable glass**. Use another material for glass that must not break.
- Leave the part `Color` white unless you want a tint.

## 6. Interactive props

Only the props in this section do something in game. The game puts shot props back at the start of every round.
Distances in these attributes are in metres unless they say studs.

| Prop | Tag it on | Tag |
|---|---|---|
| Door | the Model (or a single Part) | `KrawallDoor` |
| One-hit pot | each Part that breaks | `KrawallPot` |
| Takes several hits | each Part that breaks | `KrawallBreakable` |
| Piece that gets shot off | the Part | `KrawallDetachable` |
| Breakable window pane | the solid pane Part | `Glass` |
| Barrel you can grab and throw | the MeshPart itself | `PhysicsProp` |
| Weapon dispenser | the Model | `KrawallItemDispenser` |
| Fan, spinning object | the Model or Part | `KrawallSpin` |
| Moving platform | the Model | `MovingPlatform` **and** `KrawallAnimated` |

### Door

```
Door_Wood (Model, tag KrawallDoor, PrimaryPart = Pivot)
├── Pivot      tiny invisible Part at the HINGE, at the bottom of the door
├── Panel      MeshPart: the door
└── Handle...  any other parts that swing with it
```

- `Pivot`: `Transparency = 1`, `CanCollide` and `CanQuery` off. The whole door turns around its vertical (Y) axis.
- Build the closed door so it reaches from the hinge along the Pivot's **+X** axis, with the Pivot's front (-Z) pointing
  straight through the doorway.
- The door frame is **not** in this Model (it would swing too).
- Attributes, all optional: `MaxRotation` (degrees, 105), `OpenTime` (seconds, 0.33), `Cooldown` (0.1),
  `Prompt` (text, "open door"), `ClosePrompt` ("close door").
- The door swings to one side or the other depending on where the player stands, so leave free room on both sides.

### Pot and breakable

- Tag the **Part that gets hit**, not just the Model around it. It must have `CanQuery` on.
- `KrawallPot` disappears on the first hit.
- `KrawallBreakable` disappears after `Hits` hits (number attribute, default 3).
- The game supplies the break effect and sound. Don't model broken pieces.

### Detachable piece

One anchored Part or MeshPart tagged `KrawallDetachable`. A shot makes it come loose and fly along the shot. Optional
`DetachForce` (number, studs per second, 30). If you weld it to something, put the weld **inside** this part.

### Window pane

- The pane is its own part, separate from the frame: the frame stays when the glass breaks.
- Simplest: one part with `CanCollide` on, tag `Glass`, some `Transparency`.
- If the visible pane and the solid part are two different parts, tag the **solid** one and give it an `ObjectValue` child
  named exactly `Pane` for each other part that should disappear with it, with `Value` pointing to that part.

### Barrel (physics prop)

- **One** MeshPart (or Part) tagged `PhysicsProp`. Other parts under it do not move with it.
- The game moves it as an upright capsule made from its `Size`: height = Y, radius = half the larger of X and Z. So it
  works for barrel-like, roughly round, upright shapes. It does not tumble or rotate. Planks, chairs or long objects won't
  work.
- Put it in the map's `Props` folder, resting on a solid floor.
- Optional attributes: `Prompt` (text after "grab", default `barrel`), `Mass` (1), `Damage` (1), `LaunchForce` (25).
- Add `KrawallBreakable` too if shooting it should destroy it.

### Weapon dispenser

A machine the player uses to get a weapon.

```
Dispenser (Model, tag KrawallItemDispenser, PrimaryPart = Pivot)
├── Pivot      tiny invisible Part, on the floor under the machine, front (-Z) = the machine's front
├── Body...    MeshParts
├── Lever      MeshPart, optional animation
└── Door       MeshPart, optional animation (the flap the weapon comes out of)
```

- All parts are **direct children** of the Model (no sub-folders or sub-models), or they won't animate.
- At least **6 studs** tall: players have to look straight at it.
- `Lever` and `Door` each need `AnimNode` (text: `Lever` or `Door`) and `NodePivot` (Vector3: the hinge point, in studs,
  **measured in the Pivot's own space**).
- The `Lever` is pulled toward the front: it turns around the Pivot's **X** axis by about 84° (its top travels toward -Z), so put its `NodePivot` at the base of the handle. The `Door` is a flap hinged on its top
  edge: put its `NodePivot` on the middle of that edge; it lifts up and out to the front (about 80°, like a bin lid).
  Parts named `Reel_1`..`Reel_3` (AnimNode `Reel`) spin around the Pivot's X axis and always stop on their front face.
  Check with us if your design needs another motion.
- The machine also gives a small nod when used. The hum and sounds are added by the game.
- The mapper sets the weapons (`WeaponId` or `WeaponIds`) and can set `Eject` (Vector3, a **world** direction the weapon is
  thrown in). The weapon appears just above the Pivot.

### Spinner (fan)

Tag `KrawallSpin`, attributes `SpinAxis` (Vector3, in the object's own space, default `0, 0, 1`) and `SpinSpeed` (degrees
per second; **without it nothing moves**). It turns around the object's pivot, so put a Model's pivot on the axle. The
spin is only visual: keep `CanCollide` off on everything that turns.

### Moving platform

A Model with a `PrimaryPart`, made of the visible mesh (`CanCollide` off) and its solid `__col` copy (invisible,
`CanCollide` on). Tags and the `AnimKeys` format are in [MapMaking.md section 10](MapMaking.md#10-interactive-objects-optional).
`AnimKeys` offsets are in studs along the **world** axes.

### Anything else

Buttons, switches, animals (including birds), and anything with its own behaviour need code from us. **Ask before you
model it.**

## 7. Scenery

A prop that does nothing needs no tags: follow sections 2 to 5. Fences and grates that bullets pass through but players
don't: `CanCollide` on, tag `ShootThrough`. Lights: `Range` 60 or less, `Shadows` off. Keep particle effects rare.

## 8. Content rules (a break means rejection)

Roblox moderates the account that uploads, so one bad image or model can get us punished.

**Not allowed**, in shapes, textures, names or hidden or tiny details:
- links, web addresses, QR codes, social media names, contact details, invitations
- real brands, logos, company or sponsor names
- real people's faces or likenesses
- alcohol, bottles of drink, drugs, pills, syringes, tobacco, cigarettes, cigars, pipes for smoking
- explosives or bomb-making props, weapon-making instructions or workbenches
- gore, blood, body parts
- sexual or ambiguous shapes
- real hate or political symbols

**Rights:** only your own work, or assets whose licence allows use in our commercial game. Nothing ripped or copied from
another game, and no free Toolbox models unless we approve each one. By delivering, you confirm you can give us the rights,
as set out in your work agreement. Look at every texture at full size: watermarks are easy to miss.

## 9. Check before you send

- [ ] Triangle count is within the limit in section 3, and you listed it
- [ ] Right size next to an R15 rig; low-poly, flat shaded
- [ ] Every solid part has the correct `Material`; nothing on `Plastic`
- [ ] Everything is Anchored; no scripts
- [ ] Decomposition view: no filled holes, nothing sticking out past what you see
- [ ] Tags, part names and attributes match section 6 exactly, each tag on the right object
- [ ] Pivots are at the hinge or axle
- [ ] Textures are 1024 × 1024 or smaller, agreed with us
- [ ] Content rules checked; source files, textures and licence list attached

You cannot test the interactions yourself: they only work in our game. We test them and send you notes.
