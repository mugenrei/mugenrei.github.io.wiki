## Setup
- UE 4.27
- Kawaii Physics plugin, [this release](https://github.com/pafuhana1213/KawaiiPhysics/releases/tag/20221203-v1.10.0).
- Knowledge in model and animation modding.

## Process

1. Create a Anim Blueprint for your Model.
![UE4Editor_wT6hgZwkoq](https://github.com/user-attachments/assets/ab20f323-7ba8-4ea8-bbb8-922c3569d23b)

2. Enter your Model's settings and find Skeletal Mesh > Post Process Anim Blueprint and assign the Blueprint to it.
![UE4Editor_Iyv3o2PutC](https://github.com/user-attachments/assets/b1ef8272-7046-45d1-a26b-71ca2a988fcd)

3. Enter the Blueprint and add a Input Pose node.
![QTCgQ2GBnD](https://github.com/user-attachments/assets/9a407cdc-2214-4ce7-819a-ca6f20b09def)

4. Then add a KawaiiPhysics node.
![2KJB6f6Df9](https://github.com/user-attachments/assets/88788d12-3876-43f6-930f-71be0cb3728e)

5. Connect all the nodes, the local to component nodes will be created automatically.
![UE4Editor_sWZYU5gsN5](https://github.com/user-attachments/assets/b24cc25b-2925-4ac2-9eef-3adbd99ab0aa)

6. Create a Kawaii Physics settings variable to store the physics settings.
![CBMGWX9md4](https://github.com/user-attachments/assets/f1f34207-55b4-4286-bb8d-6f1f022a9705)

7. Click Compile then drag n' drop the KawaiiPhysicsSettings variable to the blueprint.
![Wdvz6UQcMK](https://github.com/user-attachments/assets/89136038-b5ad-4526-9b80-fe1095953c67)

8. Select the Kawaii Physics node, find Physics Settings and expose it as pin, then connect the KawaiiPhysicsSettings node to the new pin.
![UE4Editor_3SggNc77rr](https://github.com/user-attachments/assets/a0c417f5-9cf1-45e2-ad08-becf40d4840f)

9. Still on the Kawaii Physics node, find Modify Target and on Root Bone, select your the bone to receive the physics, like a boob bone! ;)
    - When selecting bones always select the root bone, like the option says, that is, the first bone in the hierarchy of the target bone. For example, if your character's boobs have Boob00_L, Boob01_L, Boob03_L, you just select Boob00_L and the whole chain will have physics. The same applies for clothing!
![UE4Editor_sDXWzAYjnI](https://github.com/user-attachments/assets/6b495e9f-64c2-44db-b63c-71943d4b5687)

10. If you press compile now you can observe the physics in action by going to an animation!
![UE4Editor_NTvMH1jUrR](https://github.com/user-attachments/assets/4e30905e-5107-4577-9359-2084aa5896b6)

12. Since boobs come as a pair, thank God, you can then add another Kawaii Physics node and chain it!
![UE4Editor_LEIzUicvVV](https://github.com/user-attachments/assets/4e415b5e-8e0d-4e4b-848d-759688ec697a)

13. Then select the other bone and connect the Kawaii Settings to the pin.
![UsXRXG4ddK](https://github.com/user-attachments/assets/c4f7cf8f-8926-48a1-b698-29de25e6b740)

14. Then you can select the Kawaii Physics Settings Node and play with the values, the most important are Damping and Stiffness.

15. Press compile and that's it!

## Extras

- You can go crazy and add all the applicable bones to the same blueprint!
![UE4Editor_8K3ehffM4F](https://github.com/user-attachments/assets/7c8e310f-5bb9-4096-9062-5437262bc992)

- You can create different Variables with different settings, for example one for Boobs and other for Clothing then assign them to different nodes.

- You can create collision capsules for each node.