# Lilly Cheat Mortar (RimWorld 1.7)

XML Def-only prototype. No C# project and no Harmony dependency.

## Install
Copy this folder into `RimWorld/Mods/` and enable **Lilly Cheat Mortar**.
Requires the vanilla Core game. No DLC is declared as a dependency.

## Included
- New, separate buildable turret Def: `Lilly_CheatMortar`
- Separate hidden turret gun Def: `Lilly_CheatMortarGun`
- Footprint: 1x1
- Construction cost: 1 Steel only
- Uses the vanilla mortar base texture and mortar projectile Def
- Automatic turret building class through the vanilla `BaseTurret` parent
- Zero warmup, zero minimum range, very large maximum range
- Accuracy stats set to 100%
- No shell inventory/reload component is added to this turret

## Important XML-only limitations
This is an initial Def-only prototype, not a verified in-game build.
Vanilla mortar firing is based on an artillery/manned-mortar workflow, while
automatic turrets use the turret target finder and turret gun verb workflow.
A Def-only conversion cannot guarantee that the mortar projectile's artillery
targeting behavior works correctly when fired by an automatic turret.

Pure Def XML also cannot reliably add a blast-radius ally-safety check.
The vanilla turret AI normally selects hostile targets, but this does not
guarantee that allied pawns/buildings will be outside the mortar explosion.

The turret gun omits ammo/reload comps, but the game must be tested to confirm
that the chosen vanilla projectile can be fired directly without a shell-loading
component in the current 1.7 build.

## Validation still required in RimWorld 1.7
1. Confirm `BaseTurret` and `BaseGun` parent resolution in the installed Core.
2. Confirm the vanilla texture paths exist in the installed Core.
3. Build the turret and test automatic hostile targeting.
4. Verify projectile spawning, shell consumption, range, and blast behavior.
5. Check Player.log for XML cross-reference or missing-field errors.

If any of those tests fail, achieving the missing behavior while remaining
strictly Def-only may not be possible; do not silently add C# or Harmony.
