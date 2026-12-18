# Making a skin for KRAWALL

A skin is a new paint job for one weapon. You paint textures on the mesh we give you. You do not change the mesh.
The game adds the wear (scratches, bare metal) itself.

A few of our skins also have their own model, effects or sounds. Those are made only by arrangement with us: don't send
them as part of a normal skin or contest entry.

## 1. What you get

For each weapon, from the `kits/skins` folder:

| File | What it is |
|---|---|
| `<weapon>.blend` | The weapon with its final UV layout and one empty material called `Skin`. No textures. |
| `<weapon>_uv.png` | The UV layout, 2048 x 2048. Grey = you can paint it. **Red = lights and lenses: your paint is ignored there.** |
| `CREDIT.txt` | Who made the weapon models. |

Most weapon models come from a pack by **Erdem Dagdelen**, licensed **CC BY** and modified for KRAWALL. If you show or
share a kit model anywhere, keep that credit with it. `CREDIT.txt` lists which kits are our own models instead.

You need Blender 4.2 or newer (free). You can paint in any other program too.

## 2. Rules for the mesh

- Do **not** move, add, delete or rename anything, and do **not** edit the UVs. Your textures must fit the layout in the kit.
- No two faces share texture space, so nothing is mirrored: text and pictures read the right way on both sides if you paint
  them on the model.
- The weapon points along Blender's +Y, with +Z up. The point (0, 0, 0) is where the hand holds it.
- The small crosses (`Grip`, `GripL`, `Muzzle`, `Eject`, `Charm`) are for the game. Leave them alone.
- Moving parts (slide, pump, cylinder ...) are painted like the rest. They use the same textures.

## 3. The maps

Every map is a **1024 x 1024** PNG, 8 bits per channel, with no transparency.

| File | Needed | Saved as | Meaning | If you leave it out |
|---|---|---|---|---|
| `color.png` | **yes** | RGB | The paint colour. No lighting or shadows painted in as if from a lamp. | |
| `rough.png` | no | greyscale | black = glossy, white = dull | the weapon's normal surface |
| `metal.png` | no | greyscale | black = not metal, white = bare metal | the weapon's normal surface |
| `normal.png` | no | RGB | tangent-space bumps, **OpenGL** style (+Y), as Blender bakes them. Flat is the colour 128, 128, 255. | flat |

- Fill past the edge of every island by at least **8 pixels** (or fill the whole background), or seams will show in game.
- Keep the normal map flat on the red areas.
- The weapon is small on screen. Big shapes read well; thin lines and tiny details disappear.

### Painting in Blender

1. Open the kit. Select the weapon and open the **Shading** workspace.
2. In the `Skin` material, add an **Image Texture** node, press **New**, and make a 1024 x 1024 image called `color` with
   **Alpha** off. Connect it to **Base Color**.
3. Open the **Texture Paint** workspace and paint on the model. Or paint `color.png` in another program using
   `<weapon>_uv.png` as a guide layer (hide that layer before you export).
4. For `rough`, `metal` and `normal`, make more images the same way. Set their **Color Space** to **Non-Color**.
   Connect them to **Roughness**, **Metallic** and (through a **Normal Map** node) **Normal**.
5. If you use procedural materials, **Bake** them into those images (Cycles, margin 8 pixels or more).
   Before you bake, click the weapon so that it alone is selected. With a marker cross selected, Blender refuses to bake.
6. Save each image with **Image > Save As**: PNG, **RGB** or **BW**, 8 bits. Saving the `.blend` does not save the images.

## 4. How wear works (you do not paint it)

Every owned skin has a **float** from 0 to 1. It never changes. It decides the tier:

| Tier | Float | Paint worn away (about) |
|---|---|---|
| Factory New | below 0.07 | 1.5 % |
| Minimal Wear | 0.07 to 0.15 | 8 % |
| Field-Tested | 0.15 to 0.38 | 22 % |
| Well-Worn | 0.38 to 0.45 | 40 % |
| Battle-Scarred | 0.45 and up | 62 % |

Paint wears off at edges first and shows bare metal in the weapon's own colour. Each tier also gets a little dirtier.
Everyone in the same tier sees the same wear; two floats in one tier look alike.

You may limit your skin's float range with `min` and `max` (for example `0` to `0.15` means it can only be Factory New or
Minimal Wear). Do **not** paint your own scratches meant to look like wear: they would show on a Factory New copy.

## 5. Content rules (a skin that breaks one is refused)

- **Your own work only.** No art, photos, textures, patterns or fonts made by someone else, unless the licence lets you
  give us the rights in section 8. If you use such material, list each item and its licence when you hand in.
- No brands, logos, trademarks, sports teams, or characters from games, films, shows or anime. No real gun-maker markings.
- No real people, and no pictures that look like a real person.
- No alcohol, drugs, tobacco or smoking, explosives, or anything about how to make weapons or bombs.
- No blood or gore, no sexual content, no insults or hate.
- No real-world hate or political symbols, including flags used as political statements.
- No links, web addresses, QR codes, usernames, social handles, contact details or invitations, even hidden or tiny.
  No signature or watermark in the textures.
- Everything must follow the Roblox Community Standards.

We may refuse or remove any skin. Roblox moderates every upload too.

## 6. Hand in

One folder, zipped, with only these files:

```
my_skin/
  skin.json
  color.png
  rough.png    (optional)
  metal.png    (optional)
  normal.png   (optional)
```

`skin.json` needs exactly these entries:

```json
{
  "id": "revolver_contour",
  "weapon": "revolver",
  "name": "Contour",
  "rarity": "Uncommon",
  "collection": "Foundry",
  "min": 0,
  "max": 1,
  "creator": "Your Name"
}
```

| Entry | Rule |
|---|---|
| `id` | 3 to 40 of `a-z`, `0-9`, `_`. Must not be taken. `<weapon>_<name>` works well. |
| `weapon` | The kit's file name without `.blend`. |
| `name` | Up to 24 characters: letters, numbers, spaces, `'` and `-`. |
| `rarity` | Your suggestion: `Common`, `Uncommon`, `Rare`, `Epic` or `Legendary`. We decide the final one. |
| `collection` | Up to 24 characters, same rule as `name`. We may change it. |
| `min`, `max` | The float range: 0 or more, 1 or less, `min` below `max`. |
| `creator` | The name to credit you by. A name only: no links or handles. |

If you have the project's Python tools, test your folder with `python3 tools/skins/check_skin.py my_skin`.

## 7. Check before you send

- [ ] All maps are 1024 x 1024 PNGs, not transparent.
- [ ] The mesh and UVs are untouched.
- [ ] No seams or unpainted gaps when you spin the model.
- [ ] Nothing in section 5, in the textures or in the names.
- [ ] You have read section 8.

## 8. Contest terms

The terms of a contest (who may enter, dates, prize, and the rights you give us) are published here **before** it opens.
Until they are, don't hand in a skin unless we have agreed terms with you.

**By handing in, you confirm that** the skin is your own work (or every outside part is listed with a licence that allows
this use), that it follows section 5, that you can give the rights in those terms, and that you accept these terms.
