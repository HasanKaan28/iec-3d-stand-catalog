# IUS Engineering Club (IEC) — 2026 3D Print & Modular Stand Catalog

**Live Interactive Catalog (GitHub Pages):** https://hasankaan28.github.io/iec-3d-stand-catalog/

A 100% single-color, zero-support, FDM-verified 3D printable merch & modular LEGO Mix-and-Match keychain library created for the **International University of Sarajevo — Engineering Club (IEC)** campus stand (`iuseng.club`).

## Core Production Workflow (Single-Color Batch Plates)
We **never** print multi-part combos together at once:
1. **Batch-print by part & color:** Load 1 PLA spool and fill the bed with one part (e.g. **20× Red F1 Helmets** on Plate 1, **30× Yellow Classic LEGO Heads** on Plate 2, **20× Dark Lord Helmets** on Plate 3). Zero AMS, zero filament swaps, zero supports.
2. **Optional wipe-clean detail:** Character bodies feature clean **recessed** eye bowls & smile grooves (45° self-supporting upper walls) — fill with a black acrylic paint pen/paint and wipe the flat cheek once, or sell raw single-color!
3. **Assemble at the stand:** Snap parts together via the universal IEC LEGO fit (`Ø 13.6 mm` base peg / `Ø 13.2 mm` hat peg, `+0.35 mm` radial clearance, 36/36 verified hollow) with 1 drop of superglue, then slide directly onto a single **25 mm split keyring** (`0.30 KM`, no tiny jump ring needed!).

## What's Inside (41 Print-Ready STLs • 1,552 LEGO Combos)
- `stl/lego/01_bases/` — **7 Modular Bases** (`B01–B07`: Brick Chimney, Coffee Mug, Gift Box, Laptop Clip, IEC Gear Stand, Plant Pot, Ramen Bowl)
- `stl/lego/02_bodies/` — **13 Character Bodies & Figures** (`C01–C07, C10–C13, C15–C16`: Pop-Out Merlin, 8-Arm Flexi Octopus, Mini Engineer Robot, Chibi Capybara, Plump Frog, Friendly Ghost, Classic LEGO Minifig Head, Programmer Rubber Duck, Chibi Cat, Mini Axolotl, Chibi Panda/Bear, Classic Astronaut Body, LEGO Skeleton Skull)
- `stl/lego/03_hats/` — **16 Swappable Hats & Helmets** (`H01–H10, H12–H14, H16–H17, H19`: Hard Hat, Santa Hat, Wizard Hat, Graduation Cap, Royal Crown, Cat-Ear Beanie, Mandarin Orange, Mushroom Cap, Viking Helmet, F1 Racing Helmet, Classic LEGO Space Helmet, Dark Lord Helmet, Pirate Bicorne Hat, Chef Toque, Cowboy Hat, Bunny Ears Hood)
- `stl/standalone/` — **5 Standalone Booth Favorites**:
  - `S02_official_merlin_kit/` — **Official IEC Mascot Merlin — 62 mm Limited Event Desk Figurine (5-Piece No-AMS Multi-Color Kit, No Keyring Loop)**: `S02_A` Navy Bell Robe, `S02_B` Peach Chibi Head, `S02_C` Flat-Printed Snow White Cloud Beard, `S02_D` Ring-Free Starry S-Curled Navy Wizard Hat, `S02_E` Flat-Printed Cyan Keyhole Magic Staff (0% supports, snap-fit!)
  - Real Scannable Spotify *"I Am From Bosnia"* Slim Bar (`B01`) & Card (`B02`), Bare Flexi Octopus (`V03C`), Print-in-Place Planetary Fidget Gear (`M01`)

## Print Settings & Smooth Layer-Line Optimization (Verified Across All 36 LEGO Parts)
- **Built-in Smooth Geometry:** Wave 3 models use high-res 32–48 Z-ring Catmull-Rom smooth spline profiles (64 radial segments), steepened crowns, and `<= 45°` bevels to prevent polygonal facet bands and stair-stepping.
- **Nozzle:** `0.4 mm` | **Infill:** `15%` | **Walls:** `2–3` (`Arachne`, `Inner / Outer`) | **Seam:** `Back`
- **Zero Layer-Line Tip:** Enable **Adaptive / Variable Layer Height** (`0.20 mm` vertical walls → auto `0.08–0.12 mm` on curved helmet tops) or slice at **`0.16 mm Optimal`**. Matte or Silk PLA visually masks layer transitions 3× better than glossy standard PLA.
- **Supports:** **OFF (0%)** — all sockets use 45° self-supporting conical roofs; all hat bails use watertight 45° teardrop YZ loops.
- **B04 Laptop Clip:** Exported flat on its side (`Z = 0.00 mm`) for zero supports and maximum clip flexibility.
