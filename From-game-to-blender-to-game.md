![z3eOGJXKIK](https://user-images.githubusercontent.com/31487005/192072136-00a87efa-7dc4-451d-92b1-6d7766dd043f.png)

Open umodel, load the game's files;

1 - Go to the character folder, export it;

2 - First as psk;

3 - Then as gltf;

Download the fork [blender3d_import_psk_psa](https://github.com/matyalatte/blender3d_import_psk_psa/releases)

Install the addon on Blender;

![g8XdYBczqY](https://user-images.githubusercontent.com/31487005/192072232-14cba4b0-21dd-4ce5-b160-b628e44b3846.png)

1 - Click import psk;

2 - Go to file > import > gltf;

3 - Select both and press "combine psk and gltf";

![XjmT38sDBI](https://user-images.githubusercontent.com/31487005/192072423-72e30c62-483e-42cb-a140-beab25b5910e.png)

1 - Select the mesh inside the armature and enter edit mode;

2 - do some edits;

![CNQDmNc6gA](https://user-images.githubusercontent.com/31487005/192072485-89080055-e961-4b53-83e1-31f4794410a6.png)

1 - Enter object mode, save the project;

2 - Select the armature;

3 - Click export as fbx;

![rLS6SHb4D8](https://user-images.githubusercontent.com/31487005/192072688-e1816da9-6101-492f-89bd-234f34548df7.png)

Open Unreal 4.23, create a blank project;

Create the character's folder structure;

Rename the fbx you exported on Blender to be the same as the character's uasset name (example SK_pla603.fbx);

Drag and drop it on the UE4's "Mesh" folder;

![UE4Editor_3fDJrbXr8v](https://user-images.githubusercontent.com/31487005/192072789-174f671d-0c3a-47f6-8665-6ede0f2dd4b5.png)

Tick these import settings: Use T0 As Ref Pose, Import Normals and Tangents;

![VgNNyNg5EG](https://user-images.githubusercontent.com/31487005/192073460-d04cef5e-3626-4ddc-ab0e-f34ba176c4f5.png)

Move the materials placeholders to the materials folder;

File > Cook Content for Windows;

![nUdm1UUiEV](https://user-images.githubusercontent.com/31487005/192073012-2184a9af-94e7-4bb9-867d-572d21f64569.png)

1 - Create the mod's folder with the character's structure;

2 - Move the mesh files on the cooked's Mesh folder to the mod's Mesh folder;

![0UJe2MZHIe](https://user-images.githubusercontent.com/31487005/192073176-5e365d59-d56f-41a5-9f83-2d261e020be1.png)

Drag the mod's folder to unrealpak's bat;

Copy the mod.pak to the game's "~mods" folder;

Fire the game;

![Ryujinx_pQH05WJaaT](https://user-images.githubusercontent.com/31487005/192073386-a72b434e-f976-4fca-b6d3-fe77349e5e64.png)
