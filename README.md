# Freezer Lid Prop

A 3D-printable prop that holds a Kenmore chest freezer lid open. It sits in the
back-right corner of the rim, next to the hinge, so it stays out of the way.
When it's not in use, two magnets let it stick to the side of the fridge.

<p>
  <img src="renders/01-outside-from-back.png" width="49%" alt="Outside face with magnet pockets">
  <img src="renders/03-inside-from-back.png" width="49%" alt="Freezer side, showing the back lip">
</p>
<p>
  <img src="renders/05-side-profile.png" width="49%" alt="Side profile">
  <img src="renders/06-underside.png" width="49%" alt="Underside, showing the lips that wrap the corner">
</p>

## How it works

- **Post:** about 110 mm tall with a rounded top. Lower the lid's side edge onto
  it and the lid rests at roughly 50–60°.
- **Back lip:** hooks 15 mm down behind the back edge of the cabinet. A lid
  resting near its hinge pushes the prop forward hard, and this lip is what
  stops it sliding.
- **Side lip:** hangs 12 mm down the outside of the cabinet, in the gap by the
  fridge. Together with the back lip it wraps the back-right corner. Nothing
  touches the sloped inner edge of the rim.
- **Flat outside face:** the post, base and side lip are flush on the fridge
  side, with two magnet pockets in that face.

The prop sticks out about 4 mm past the side of the freezer, so the gap to the
fridge needs to be at least 5 mm.

## Files

| File | What it is |
|---|---|
| `freezer-lid-prop-print.stl` | **Send this to the printer.** Already laid flat for printing. |
| `freezer-lid-prop-print.3mf` | The same, as 3MF (millimetres) |
| `freezer-lid-prop.stl` | The same part, in the position it sits on the freezer |
| `freezer-lid-prop.sc` | The parametric SolidCraft design |
| `renders/` | Preview images |
| `photos/` | Reference photos of the freezer |

## Print settings

| Setting | Value |
|---|---|
| Material | PLA, Tough PLA or PETG. PLA is fine: the prop sits on the rim at room temperature. |
| Orientation | Lying on the large flat face (the magnet side). The print files are already oriented this way. |
| Supports | None |
| Walls | 4 |
| Infill | 25–30% |
| Layer height | 0.2 mm |
| Scale | 100%. Don't resize: it has to fit the rim and the magnets. |
| Size | About 145 × 125 × 62 mm as printed |

## Magnets

- Two **N52 neodymium disc magnets, 20 × 3 mm** (about 3/4" × 1/8"). Search
  Amazon for "N52 neodymium disc magnets 20 x 3 mm".
- The pockets are 20.4 mm across and 3.2 mm deep, so the magnets sit flush.
- Glue them in with 2-part epoxy; super glue doesn't grip PETG well.
- Which way up the magnets go doesn't matter.

Optionally, stick thin rubber pads on top of the post and under the base for
extra grip.

## Adjusting the design

Open `freezer-lid-prop.sc` in SolidCraft and change these parameters:

| Parameter | Default | What it controls |
|---|---|---|
| `post_h` | 110 mm | Post height. Taller opens the lid wider. |
| `post_y` | 60 mm | How far forward of the back edge the post sits |
| `rim_side` | 58 mm | Width of the base across the side rim |
| `lip_drop` | 15 mm | How far the back lip hangs down behind the cabinet |
| `lip_w` | 45 mm | Width of the back lip. Keep it clear of the hinge. |
| `side_drop` | 12 mm | How far the side lip hangs down the outside |
| `clr` | 1 mm | Gap between the side lip and the cabinet |
| `side_t` | 3 mm | Side lip thickness |
| `mag_d`, `mag_depth` | 20.4, 3.2 mm | Magnet pocket size |

## Reference photos

<p>
  <img src="photos/IMG_4311.jpeg" width="32%" alt="The freezer with its lid open, next to the fridge">
  <img src="photos/IMG_4312.jpeg" width="32%" alt="A speed square standing in for the prop in the back-right corner">
  <img src="photos/IMG_4316.jpeg" width="32%" alt="The back-right corner of the rim">
</p>

All the photos are in [`photos/`](photos).

## Original prompt

This design was modeled by Claude Code (driving SolidCraft) from this request:

> We have a kenmore chest freezer. We need some sort of prop or wedge to hold
> the door open. I'm thinking something that can wrap around the edges and/or
> sides and/or back and/or the outside edge of the door. It needs to be able to
> remain in place. Also, some way to put a magnet on it would be great so we can
> stick it to our fridge, feel free to spec out a strong magnet from Amazon.
>
> I have placed a bunch of reference photos in the `photos/` directory.
>
> Please model something we can print in solidcraft.

Later changes, also from the conversation:

- The side hook was first modeled going down into the freezer. The inner edge
  of the rim is sloped, so it was moved to hang down the outside of the cabinet
  instead.
