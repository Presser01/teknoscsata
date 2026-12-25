# Saját karaktermodellek (opcionális)

Ha ide teszel egy `turtle.glb`, `owner.glb` (és női alkatként `owner_fem.glb`) fájlt, a játék a procedurális modellek
(harcos teknős, gazda) helyett ezeket használja. Ha nincs fájl, vagy hibás, marad a procedurális.

## Követelmények
- **Formátum:** glTF binary (`.glb`), Y felfelé, a karakter **+Z irányba néz** (a Mixamo-export ilyen).
- **Csontváz:** humanoid. Felismert névkonvenciók: Mixamo (`mixamorig:LeftUpLeg`, `RightArm`, …),
  Unreal (`thigh_l`, `upperarm_r`, …), Unity/VRM (`LeftUpperLeg`, …), Blender (`thigh.L`, …).
  Kellenek: `Hips`, `Spine`, `Head`, bal/jobb comb, bal/jobb felkar; a gazdához még jobb alkar és jobb kéz
  (ezt a kart célozza a játék IK-ja simogatásnál / izzócserénél).
- **Méret:** mindegy, a játék magasság alapján normalizálja (teknős ≈ 2,1 egység, gazda ≈ 23 egység).
- **Animáció:** nem kell – a játék a saját procedurális mozgását (járás, ütés, tartás, négykézláb,
  hajolás) viszi át a csontokra.
- **Méretkeret:** osztott képernyőn 4 teknős + gazda fut egyszerre: teknősönként ~20–30k háromszög,
  2k (2048×2048) textúrák ajánlottak.

## Javasolt út
1. Koncepcióképből 3D: Meshy / Tripo / Rodin (Hyper3D) → textúrázott `.glb`/`.fbx`.
2. Rig: mixamo.com → feltöltés, automatikus rig, letöltés *FBX, without skin animation*.
3. FBX → GLB: Blenderben import, majd *Export → glTF 2.0 (.glb)*.
4. Másold ide `turtle.glb` / `owner.glb` néven, és indítsd újra a játékot.

Az asztali (Electron) kliens a buildet `app://` protokollon szolgálja ki, így ott is betöltődnek a GLB-k.

A mellékelt `turtle.glb` Kjarn, a vándorteknős: az `art/kjarn_turtle/` szkriptjei készítik (Blender; `export_kjarn_glb.py
--tris 25000` → ~25k háromszög, 2k textúrák, a `TeamCloth` anyagot a játék a csapatszínre festi).

A mellékelt `owner.glb`-t az `art/owner_sample/rig_owner.py` készíti a `sample.glb`-ből (csak Python: numpy, scipy, Pillow; az arcot a `face_paint.py` rajzolja).
A női alkat (`owner_fem.glb`) az `art/owner_sample/rig_owner_fem.py` munkája a `sample_fem.glb`-ből, ugyanazon a csontvázon.
A Gazdi-szerkesztő csúszkái, színei és kiegészítői erre a modellre vannak bemérve (`src/gen/ownerGlbShape.ts`): más
`owner.glb`-hez az ottani pontokat (`GLB_JOINTS`, `GLB_FACE`) is át kell írni. A régi modell szkriptje:
`art/full_body_character/export_game_glb.py` (felülírná a mostanit).
