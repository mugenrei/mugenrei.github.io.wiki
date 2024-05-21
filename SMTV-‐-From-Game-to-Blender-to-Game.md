### Step 0: Programs you need

- Unreal Engine 4.23.1, you can get it on the [Unreal Engine Downloader Launcher](https://store.epicgames.com/en-US/download).
    - Tip: You can install to any folder, create a shortcut to the UE4Editor.exe then remove the launcher later.
- [Blender](https://www.blender.org/download/), I've used [Version 3.6](https://download.blender.org/release/Blender3.6/blender-3.6.9-windows-x64.msi).
- [UModel](https://www.gildor.org/en/projects/umodel#files).
    - [This executable can extract SMTV's UI textures, you won't be doing that in the guide, but keep it in mind.](https://github.com/mugenrei/mods/blob/main/tools/umodel_smt5.exe).
    - If you want to have it, put on the folder you extracted UModel alongside the default exe.
- An emulator set-up with the keys, either Ryujinx or Yuzu, to extract the game's files.

---

### Step 1: Extract game's files

- On Ryujinx:
1. Add a game folder with SMTV's .NSP inside.
2. Right click the game > Extract Data > RomFS.
3. Select the folder, click OK and wait.

- On Yuzu:
1. Add a game folder with SMTV's .NSP inside.
2. `Right click the game > Dump RomFS`.
3. **Select Program**, click OK.
4. **Full**, click OK.
5. It will should extract the game to `%APPDATA%/Yuzu/dump/010063B012DC6000/romfs`.

---

### Step 2: Export Character from UModel

1. **Extract UModel**.
2. Open either the **default** or **modified executable**.
3. In `Path to game files`, click `...` and browse the `Path/to/SMTV/ExtractedRomFS`.
4. Tick `Override game detection`.
5. On the `First dropdown`: **Select Unreal engine 4**, `Second Dropdown`: **Select Unreal engine 4.23**.
6. `Platform`: **Select Nintendo Switch**.
7. **Click OK**.
8. Input the `AES` key `0x5B23532568E0C4E82F4ABC7B22BCAC3599006FD106D9CD8AACD1BD4393FFDC61` and click OK.

- **Alternatively**:
    1. On the **UModel folder** right-click on any blank space, then `New > Text Document`.
    2. Name it `Start.bat`.
    3. Open it and paste the following:
    - `"umodel.exe" "Path/to/SMTV/ExtractedRomFS/Project/Content/Paks/pakchunk0-Switch.pak" -game="ue4.23" -nsw -aes=0x5B23532568E0C4E82F4ABC7B22BCAC3599006FD106D9CD8AACD1BD4393FFDC61`
    4. **Open it**, it's a nice shortcut!

9. Go to the character folder:
- For **Chadhobino**, the protagonist as Nahobino, go to `Game/Design/Character/Player/pla603_hero_union/Mesh`.
10. Single click `SK_Pla603.uasset` and click `Export` on the program's footer.
11. Set an **output folder**, then in `Skeletal Mesh`, under `Mesh Export`, **select ActorX (psk)** then click OK.
12. Again, single click `SK_Pla603.uasset` and click `Export` on the program's footer.
13. Set an **output folder**, then in `Skeletal Mesh`, under `Mesh Export`, **select glTF 2.0** then click OK.
14. **Close Umodel**.
---

### Step 3: Install Blender Addon

1. Download this fork of [blender3d_import_psk_psa](https://github.com/matyalatte/blender3d_import_psk_psa/releases).
2. **Open Blender**, go to `File > Preferences > Add-ons`.
3. **Install the addon** on Blender and enable it by ticking it's box.
4. You should see the PSK addon in the `CTRL`+`N` sidebar on Blender's viewport.
5. **Open it**.

---

### Step 4: Import and Combine Files in Blender

1. **Click import PSK**.
2. Go to `File > Import > GLTF`.
3. Click on the **Armature Object** (imported PSK) then CTRL click the **GLTF imported Object**.
4. Click on **Combine PSK and GLTF** in the PSK addon.

![Combine Objects](https://user-images.githubusercontent.com/31487005/192072232-14cba4b0-21dd-4ce5-b160-b628e44b3846.png)

---

### Step 5: Editing Mesh in Blender

1. Select the mesh inside the armature and enter **edit mode**.
2. **Do some edits**, you can just move some vertexes.

![Dummy Edit](https://user-images.githubusercontent.com/31487005/192072423-72e30c62-483e-42cb-a140-beab25b5910e.png)

3. Or you can enter Blender's sculpt mode tab and give that a go.
4. Enter **Sculpting tab**[1], then expand your **Armature Object**[2], **select the Mesh**[3] and enter **Sculpt Mode[4]**.

![Sculpt Mode](https://github.com/mugenrei/mugenrei.github.io/assets/31487005/58767284-40a4-4f6e-a321-a745eabb1d4e)

5. After that you can enable **symmetry mirror to aid you**[1], then you can change your **brush options**[2] or select a **different mode**[3].

![Sculpt Settings](https://github.com/mugenrei/mugenrei.github.io/assets/31487005/a4103f6b-657b-4ba0-9311-fffcdb2e2f2a)

6. Then **brush your model**! You can use this to maybe **improve that female model**, or to do **Giga Chadhobino**!

![Brushing](https://github.com/mugenrei/mugenrei.github.io/assets/31487005/7a9c6bc6-9e56-4196-a3d0-f991246cbda4)

---

### Step 6: Export from Blender

1. Enter **object mode** and save the project.
2. Select the **Armature object**.
3. Make sure it is named **Armature**.
4. Click **export as FBX**.

![Exporting](https://user-images.githubusercontent.com/31487005/192072485-89080055-e961-4b53-83e1-31f4794410a6.png)

---

### Step 7: Import to Unreal Engine 4.23

1. Open **Unreal Engine 4.23** and create a blank project.
2. Create the character's **"Mesh" folder** structure.
- For **Chadhobino** it is `/Content/Design/Character/Player/pla603_hero_union/Mesh`.
3. Rename the FBX you exported from Blender to match the character's uasset name (e.g., `SK_pla603.fbx`).
4. Drag and drop it into the UE4's **"Mesh" folder**.

![Importing](https://user-images.githubusercontent.com/31487005/192072688-e1816da9-6101-492f-89bd-234f34548df7.png)

---

### Step 8: Set Import Settings

1. Tick these import settings: **Use T0 As Ref Pose**, **Import Normals and Tangents**.

![Import Settings](https://user-images.githubusercontent.com/31487005/192072789-174f671d-0c3a-47f6-8665-6ede0f2dd4b5.png)

---

### Step 9: Prepare for Cooking

1. Create the **"Material" folder**
- Again, for **Chadhobino** it is `/Content/Design/Character/Player/pla603_hero_union/Material`.
2. Move the materials placeholders that UE4 created to the **Material folder**.

![Cooking](https://user-images.githubusercontent.com/31487005/192073460-d04cef5e-3626-4ddc-ab0e-f34ba176c4f5.png)

3. Go to **File > Cook Content for Windows**.

---

### Step 10: Create Mod Folder

1. Create the mod's working folder, in this case the **example folder**.
2. Inside this folder you:
- Extract the `UnrealPak.exe` and the `BAT file` accompanying it.
- Create a folder for the pak, in this example the **exahero folder**.
3. Create the mod's folder structure from UE4 inside the **exahero folder**.
- `exahero/Project/Content/Design/Character/Player/pla603_hero_union/Mesh`.
- No need for the Material folder.
4. Move the mesh files from the **cooked's Mesh folder** to the **mod's Mesh folder**.
- Should be inside `D:\Documents\Unreal Projects\ProjectName\Saved\Cooked\WindowsNoEditor\ProjectName\Content\Design\Character\Player\pla603_hero_union\Mesh`
- Don't move the Skeleton uasset, otherwise it will break the game.

![Mod Folder](https://github.com/mugenrei/mugenrei.github.io/assets/31487005/8eba9b4b-27e2-4ff7-b044-a75d277b8180)

---

### Step 11: Package and Install Mod

1. Drag the mod's **exahero folder** to **unrealpak's BAT**.

![Paking mod](https://github.com/mugenrei/mugenrei.github.io/assets/31487005/65845995-bd6b-4b51-831a-de9bb3581fa5)

2. Copy the `mod.pak` to the game's **~mods folder**.
- Refer to my Mod installation guide if you have inexperience installing mods.
3. **Fire up the game**.

---

### Open the game
- You should notice the changes you did!

![Fire the Game](https://user-images.githubusercontent.com/31487005/192073386-a72b434e-f976-4fca-b6d3-fe77349e5e64.png)

---

Enjoy your modding!