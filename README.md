# Tibia Global Sprites

Sprite assets from Tibia Global (Tibia 15.40 client), exported from the client's LZMA sprite sheets (`sprites-*.bmp.lzma` + `catalog-content.json` + `appearances-*.dat`) into individual PNGs.

Most files are sheets, not single frames. Dimensions are multiples of the sprite cell size, so animation sits inside the same image. An outfit at 256×576 is a 4×9 grid of 64×64 cells, and effects are tall strips of stacked frames.

| Folder   | Files  | Size     | Common size   |
| -------- | ------ | -------- | ------------- |
| itens    | 44,368 | 132.4 MB | 32×32, 64×64  |
| effects  | 245    | 1.6 MB   | 32×256        |
| outfits  | 1,512  | 139.1 MB | 256×576       |
| missiles | 76     | 0.2 MB   | 96×96         |

196 appearances (194 items, 1 outfit and 1 effect) were empty and were not included.

Names carry the appearance id from `appearances-*.dat`, zero-padded, so they sort the way you'd expect: `item_00100.png`, `outfit_00002.png`, `effect_0001.png`, `missile_001.png`.

Folders are split by id range (`itens/00000-00999/`, `outfits/01000-01999/`). `effects` and `missiles` stay flat at 245 and 76.

## Outfits

Every outfit PNG is a grid of finished frames, already composed the way the client draws them: the base sprite with each addon layer stacked on top, smaller sprites aligned to the bottom-right corner of the cell.

- 4 columns per row: the four directions in client order — north, east, south, west.
- Rows follow the frame groups in file order: the idle group first, then the walking group when the outfit has one. Inside a group come all animation phases of the unmounted frame, then all animation phases of the mounted frame (only outfits with a mounted variant).
- Cell size is 64×64; a few small outfits use 32×32.
- Colour masks are not baked. Layer 1 of a two-layer outfit is the red/green/blue/yellow recolour mask the client uses to tint an outfit, while layer 0 is already the default coloured look, so these PNGs show the default colours. The raw cells, mask sprites included, are in the flat layout kept in git history (commit `2a17560`).

The PNGs are bare: `IHDR`, `IDAT`, `IEND` and nothing else.

Tibia and all related names, characters, and assets are trademarks and copyrights of CipSoft GmbH.
