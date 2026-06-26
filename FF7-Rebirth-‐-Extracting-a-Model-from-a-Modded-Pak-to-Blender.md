## Step 0: Programs you need

- **Final Fantasy VII Rebirth** installed on PC.
- For Rebirth, download the [Final Fantasy VII Rebirth UModel build on this thread](https://www.gildor.org/smf/index.php/topic,9160.0.html)
- OR [FModel](https://github.com/4sval/FModel).
    - FModel is nice to inspect paths and packages.
    - UModel is what I would use first for the mesh export in this case.
- Blender 3.6 is a safe choice for the PSK addon below.
- [blender3d_import_psk_psa fork](https://github.com/matyalatte/blender3d_import_psk_psa/releases).

---

## Step 1: Put the mod pak in the correct place

Find your FF7 Rebirth install folder.

On Steam, it is usually something like:

```text
steamapps\common\FINAL FANTASY VII REBIRTH
```

The pak folder is:

```text
steamapps\common\FINAL FANTASY VII REBIRTH\End\Content\Paks
```

Create a `~mods` folder inside `Paks` if it does not exist:

```text
steamapps\common\FINAL FANTASY VII REBIRTH\End\Content\Paks\~mods
```

Put the modded pak there:

```text
FINAL FANTASY VII REBIRTH
└─ End
   └─ Content
      └─ Paks
         ├─ pakchunk0-WindowsNoEditor.pak
         ├─ pakchunk1-WindowsNoEditor.pak
         └─ ~mods
            └─ YourMod_P.pak
```

- The mod pak usually only contains the replaced mesh.
- The skeleton is usually still in the base game paks.
- If you open only the mod pak, UModel may say it cannot find the skeleton.
- If you open the full `Paks` folder, UModel can see both the game files and the mod override.

---

## Step 2: Open the game Paks folder in UModel

1. Open **UModel**.
2. In `Path to game files`, click `...`.
3. Select this folder:

```text
steamapps\common\FINAL FANTASY VII REBIRTH\End\Content\Paks
```

4. Tick **Override game detection**.
5. Select:
    - `Unreal engine 4`
    - `Unreal Engine 4.26`
6. Click **OK**.

---

## Step 3: Find the model the mod is replacing

The modded pak does not always show up as a nice obvious file named `TheModdedModel.uasset`.

Usually, the mod replaces an existing game mesh, so you need to find the original model path that the mod overrides.

For example:

```text
End/Content/...
└─ Character folder
   └─ Mesh
      └─ SK_Something.uasset
```

What you are looking for:

- A **Skeletal Mesh** asset.
- Usually starts with `SK_`.
- Usually inside a character / player / costume / mesh folder.
- If it is an Yuffie body mod, find the Yuffie body/costume mesh it replaces.

You can also open the model preview in UModel to check whether it is the modded one.

---

## Step 4: Export the model from UModel

1. Single click the skeletal mesh you want.
2. Click **Export** on UModel's bottom bar.
3. Choose any export folder you can find again later.

Example:

```text
D:\Modding\FF7R2\Exports\Yuffie_Mod_Extract
```

4. Export once as:

```text
Skeletal Mesh > Mesh Export > glTF 2.0
```

For Rebirth playable characters, **glTF is needed** because it preserves more bone weights correctly, you'll use it to merge with the psk when you're editing it.

5. Export a second time as:

```text
Skeletal Mesh > Mesh Export > ActorX (psk)
```

You can put both exports in the same folder.

---

## Step 5: Import into Blender

### PSK + glTF combine workflow

Use this if your workflow needs the PSK skeleton but the glTF mesh looks better.

1. Install and enable the PSK/PSA addon in Blender.
2. Import the `.psk` first.
3. Import the `.gltf` second.
4. Select the PSK armature.
5. CTRL-click the glTF mesh.
6. Use the addon option to combine PSK and glTF.

---

Enjoy your modding!
