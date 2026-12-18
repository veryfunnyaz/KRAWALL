# Making a weapon model for KRAWALL

This is for a modeller who makes or replaces a weapon model. To paint an existing weapon, read
[SkinMaking.md](SkinMaking.md) instead.

**Agree the weapon with us first.** A model that replaces one players already have skins for needs the old UV layout to
change, which breaks every one of those skins. We only do that on purpose.

## 1. Reference

Ask us for the kit (`kits/skins/<weapon>.blend`) of the weapon you are replacing, or of the closest one. It shows the
right size, direction, hand position and marker points. It has its final UV layout and no textures or moving parts.
Do not copy its shape into your model: your model must be your own work. Kit models credited in `CREDIT.txt` keep that
credit.

## 2. Scale, axes, origin

- Blender, 1 unit = 1 game "model unit". As a guide, one real metre is about **3.6 units**.
- Typical longest side: pistol 1.1 to 1.9, compact gun 2.2 to 3.2, rifle 3.2 to 4.7, knife or short blade 1.7 to 2.0,
  long melee 3.9 to 4.4, thrown item 0.7 to 1.1. Match your reference kit. We can scale a model evenly to fit; we cannot fix
  its proportions.
- **Guns:** the muzzle points along **+Y**, up is **+Z**, right is +X.
- **Blades and clubs:** the long side points **up (+Z)**, the cutting edge faces **+Y**.
- **Origin (0, 0, 0)** is the middle of the main hand's grip. Apply all transforms (location 0, rotation 0, scale 1).

## 3. Marker points (Blender empties)

Add these empties, with exactly these names:

| Name | Where |
|---|---|
| `Grip` | At the origin: the main hand. |
| `GripL` | The second hand. Two-handed weapons only. |
| `Muzzle` | The front end of the barrel; for a blade, its tip; for a thrown item, its top. |
| `Eject` | Where casings come out, on the right side. If nothing ejects, the same place as `Muzzle`. |
| `Charm` | On the **left** side surface, a little behind and below the barrel line. |

The hands are Roblox block arms with no fingers. Leave room for a block-shaped hand at `Grip` and `GripL`, and make the
two grips look like something a person could really hold with two hands.

## 4. Moving parts

The game animates only parts that are **separate objects with these names**:

| Name | Used for |
|---|---|
| `Slide` | a pistol slide that kicks back |
| `Bolt` | a bolt or charging handle |
| `Pump` | a pump fore-end |
| `Magazine` | a magazine that comes out on reload |
| `Cylinder` | a revolver cylinder |

- Add only the parts the weapon really has. Everything else is joined into **one** object named after the weapon.
- Model each part in its resting position, as its own closed shape, so no hole shows when it moves.
- A part can only animate if the weapon's animation uses it. Tell us which parts you made.
- Parents and positions must not change the shape: apply transforms on the parts too.

## 5. Triangles and style

- **Aim for 1,000 to 3,000 triangles** for the whole weapon, all parts together, and **never more than 6,000**. Of our 74
  weapons, half have 1,200 or fewer, nine in ten are under 3,000, and the most detailed has about 6,000. Small items can be
  well under 1,000. Simpler is better; a new weapon must not look more detailed than the others.
- Low-poly, flat shaded, clear silhouette. It must be easy to recognise at a distance and not fill the screen in first person.
- Closed, solid pieces that touch each other: nothing floating, no zero-thickness faces, no faces seen from behind.

## 6. Materials and textures

**You do not paint textures.** We bake the PBR maps (colour, roughness, metalness, 1024 x 1024) from your material names,
so every weapon can take skins the same way. Name each material `c:<hex colour>:<finish>`, for example `c:3a3d42:metal`.

| Finish | Looks like | Skins paint over it |
|---|---|---|
| `metal` | metal | yes |
| `matte` | plastic, rubber, paint | yes |
| `wood` | wood | yes |
| `glow` | lights | no |
| `lens` | glass, optics | no |

- No normal map, no image textures.
- Do not make the final UVs: our tool unwraps the whole weapon into one layout with no overlaps. After the weapon is
  released that layout is frozen.

## 7. Content rules

- Your own work, or a licence we can use and credit by name. Tell us about every outside part.
- Fictional designs. No brands, logos, maker markings, serial numbers, or real product names (not in object, material or
  file names either).
- Nothing that shows how a real weapon or explosive works inside or is made. Grenades and mines are invented sci-fi gadgets.
- No alcohol, drugs, tobacco, blood or gore, hate or political symbols, real people.
- No links, QR codes, usernames, handles, signatures or watermarks.
- Everything must follow the Roblox Community Standards.

## 8. Hand in

- One `.blend` named after the weapon, containing only the weapon, its moving parts and the empties.
- A side view and a three-quarter view picture.
- A note: which weapon it is, which moving parts it has, and the name to credit you by.
- A written statement that you made it and that we may use and change it in the game.

We fit, check and import it by hand; there is no automatic checker for new models. We may send it back with a fix list.
