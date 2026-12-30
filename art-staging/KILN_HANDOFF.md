# Handoff for Kiln-GamePatch: Dragon & Panda art fix (DRAFT, not sent)

Nothing has been committed, pushed or deployed. Everything below is a draft for review, and it needs Nic's OK before anything ships.

## Source
- dragonandpanda.com and dragon-and-panda.vercel.app serve `plaza/` from nicsins/cyberpunk-burning-man (main @ 5d19808, "Add link to Agentic Commerce Deep Dive"). The live `world.js` and `index.html` are byte-identical to `plaza/world.js` and `plaza/index.html` at that commit.
- plaza.dragonandpanda.com is a separate build (Vercel project dawn-able-terra-terra). I did not find its source repo.

## Problems found (live, 2026-12-30 ~4:35 PM CT)
1. **Neon Plaza (dragonandpanda.com) has no character art.** `plaza/world.js` builds the panda and dragon from primitive shapes (`figure()`: spheres and cones), the NPCs are capsules, the hostiles are tetrahedrons, and the scene is very dark. See `shots/apex-boot.png` and `/workspace/dp-audit/01_neon_plaza.png`.
2. **plaza.dragonandpanda.com pickups and drone show a baked magenta background.** These sprites are opaque: drone.png, ammo, bomb, knife, lighter, mg, nunchucks, pistol, rifle, staff. You can see the magenta squares in `/workspace/dp-audit/03_plaza_combat.png` and `04_demo_plaza.png`. The panda, dragon, hostile and enemy-drone sprites there are already cut out.
3. **The /emotes.html Grokzilla emotes are JPGs with a black background.**
4. dragonandpanda.com has no favicon (`/favicon.ico` returns 404).
5. The plaza.dragonandpanda.com landing hero is a robot figure, not the dragon or the panda. This is a design call for Nic.

## Draft assets ready in /workspace/dragon-panda-art-fix/fixed/
- `plaza-sprites/{drone,ammo,bomb,knife,lighter,mg,nunchucks,pistol,rifle,staff}.png`: magenta keyed out to alpha, with the fringe despilled. Same dimensions as the originals. Before/after: `shots/plaza-sprites-before-after.png`.
- `neon-plaza/`: cut-out character art to use as billboards: panda.png (732x1135), dragon.png (1319x1334), hostile.png, enemy-drone.png (from plaza.dragonandpanda.com/sprites), plus the_man.png, cbm_npc_fox.png and cbm_npc_shaman.png (from the CBM CDN @fae0c84).
- `emotes/grokzilla-*.png`: the earlier alpha cutouts from `/workspace/games/panda-cyber/fixed/emotes/`. They look cleaner than a fresh luminance key.

## Requested code changes (draft branch only)
1. plaza.dragonandpanda.com: replace the 10 magenta-backed sprites with `fixed/plaza-sprites/*` under the same filenames, and make sure the sprite materials use `transparent: true`.
2. Neon Plaza `plaza/world.js`: swap the primitive `figure()` panda and dragon, the capsule NPCs and the tetrahedron hostiles for camera-facing billboard sprites (THREE.Sprite or a plane) using `fixed/neon-plaza/*`. Keep the primitives as a fallback if a texture fails to load. Raise the ambient light or exposure so the characters read. Add the sprites under `plaza/sprites/`.
3. `plaza/emotes.html`: point the images at the alpha PNGs in `fixed/emotes/`.
4. Add a favicon (for example, a crop of the panda sprite).

## Verify
- Serve locally and screenshot the Neon Plaza gameplay, plaza combat and /emotes.html. There should be no magenta squares, no black emote boxes, and the dragon and panda should be recognisable.
- Do not deploy to production without Nic's OK.
