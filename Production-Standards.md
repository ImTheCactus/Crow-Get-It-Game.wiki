This page looks into the production standards for all stages of production to ensure consistency in quality of work produced and quality of communication.

> This page is incomplete. The following information needs to be fulfilled.

## 3D Modelling ##

Before starting, please keep in mind the relevant style limitations listed and explained in the [[ style guide | style guide ]].

When modelling assets in Autodesk Maya, it's important to fix any non-manifold geometry and remove any polygons with five or more sides. In order to keep the style consistent across all assets, it's crucial to set all edges of all models to 'hard edges', the process is visible below on [[ Cawson's | NPC Profiles & Quests ]] model.

![CawsonHardEdges](https://github.com/ImTheCactus/Crow-Get-It-Game/assets/128340411/68682528-436f-4475-8ac2-59c12e12141d)

You may notice that the the above model uses more quads than tris as it allows for more poly-loops and thus better and more effective skin weights when it comes to the rigging stage. At this point, it's crucial to model characters with functional joints and ensuring they have more quads at joints for the same reason. Whereas environmental pieces not need this level as treatment as they aren't rigged and animated. When it comes to start a model, it's encouraged to start with a cylinder with roughly 10 sides and rotate the shape 90 degrees so that it rests horizontally. From there the modeller can extrude the edges using various references produced by the concept artists as well as any other sourced references.

In addition, in the terrain where ground components are the modeller can add subtle noise add to the ground mesh. This method subtly textures the ground and provides some visual intrigue as it adds more detail with the shading and light system(s). The tutorial to learn how is listed below:

* "Random Noise in Maya (Tips & Tricks)" (2022) by Alan Balodi on Youtube: https://www.youtube.com/watch?v=mzAzkXqtIss

There's also the small detail of making sure all characters (or at least characters that move pending on the player's controls - like Cawson), that the model faces the Z axis so when controlled in Unity, the model doesn't slide around on the wrong angle. For context, the model in this image has already been rigged and animated.

![ZAxis](https://github.com/ImTheCactus/Crow-Get-It-Game/assets/128340411/3b9edf05-004b-490a-bec3-e14a3c8e8a58)

## Texturing ##

Before starting, please keep in mind the relevant style limitations listed and explained in the [[ style guide | style guide ]].

On the right is the texture set-up in Autodesk Maya for accurate testing purposes using the below hex codes for environmental colours. Unfortunately, when we export the .FBX models, it doesn't retain the complete texture, only the data of how many materials a certain model used and what they're called. Meaning, it's still important to precisely name materials and use them wisely - the detail of making them accurate to the final Unity rendered texture is to help save time so that the texturer doesn't need to repeatedly export from Maya and import into Unity to test textures.

Once content with the model is exported, the designer must create a material with the below settings to recreate the textures and apply the models - again, ensuring the materials are aptly made (please refer to the [[ naming standards | Naming standards ]] page for more details). You can see from the two grass materials that the orbs that display the colours look rather different, but in both Unity and Maya respectively, there is no difference as they both share the same hex code.

![EnvironmentTexturing](https://github.com/ImTheCactus/Crow-Get-It-Game/assets/128340411/27346a02-3f1b-416c-8321-31ee6d843ea7)

## 3D Rigging ##

Rigging is a must-have in order to animate custom models. When it comes to rigging, it helps to take inspiration from the movements and skeletal structure of pre-existing creatures. You can see in Chip's case, the skeleton has been highlighted to become rainbow to standout against the black wireframe and skeleton reference in the background. Each bone follows that of a realistic bone placement, meaning there are multiple bones along the spine with a slight curve, the elbow leg bones pointing both front and back for the legs etc. For this step it's crucial that the rigger has plenty of references of their target animal so they can understand the structure and the movements capable due to said structure.

For instance, the elbows of Chip's front legs point backwards while their back leg's knees point forward. This is how the bones are placed and by replicating this structure we have a more accurate rig which will make it easier for the riggers to animate Chip like a real bear. However, once the bones are placed, there's the consideration of IK handles to be made.

![ChipRigging](https://github.com/ImTheCactus/Crow-Get-It-Game/assets/128340411/8769b336-2843-40a1-9c3b-fd4e92a64174)

IK handles can be thought of as the muscles around the bones. We don't need too many 'muscles' for each character model for this project, roughly four per character and typically each to do with the legs/wings. There are two main IK handles called 'Single-chain solver' (SC) and 'rotate-plane solver' (RP). The difference being RP is good for knees and elbows. It allows for two separate joints within the same chain to move towards or apart from each other while the joint(s) inbetween move accordingly to that and the pole vector. In the instance of a knee, the pole vector would be in front of the knee as it directs where said knee should bend. Compared to a SC IK handle which can rotate but the any joints inbetween would move alongside the affect joint. This IK handle is handy for things like feet or hands as they need to remain adjoined to the leg or wrist. If you move the arm or leg, the hand or foot moves along with it. Below is a Youtube tutorial breaking down this information and how to add them to a skeleton - as well as creating the skeleton itself.

* "Rigging a quadruped character in Maya" (2021) by Conor O'Kane on Youtube: https://www.youtube.com/watch?v=Qunol1EYdd8

In addition to the below tutorial that was very helpful for winged creatures like Cawson.

* "Maya 2016 tutorial : Rigging a bird with IK handles and curves" (2016) by MH Tutorials, the Modeling Hub on Youtube: https://www.youtube.com/watch?v=ZTDSZ5s8tQo

O'Kane also explains how to create simplistic controls with primitives. However, for the case of this project, all controls will be made of NURBS curves to keep the scene clean and easily make sure they aren't rendered. The structure of the controls should be that there is a main control which moves the whole mesh and the child controls. This is the largest one at the base on the ground. The second highest on the hierarchy is the spine followed by the legs, head and tail. By ordering controls like this, it makes it easier for the animator to pose the whole body from the spine to sit Chip down. This model also has some finer controls for the ears. This is an unnecessary detail, in the case where you think a detail may not be used, discuss with your team to see how they want to animate/pose the character later and see whether they need control over the details like the ears or toes etc. In addition, there are the pole vector NURBs curves to point the knee joints of the rotate-plane solver IK handles.

![Ctrls](https://github.com/ImTheCactus/Crow-Get-It-Game/assets/128340411/3c119eea-e834-4335-b56b-b94692965a33)

Lastly, is the refining stage of adjusting skin weights. Skin weights control the affect the previously created controls have on the mesh itself. It's strength is visualised along a black and white gradient with black meaning the geometry is not affected at all and white meaning it's affected entirely - each shade of grey indicates varying amounts that the controls warp the mesh. In the case of the tail control, only the tail tip is white and transitions back to black as the mesh reaches the pelvis area. That way when the tail control is rotated, only the tail moves and the rest of the body does not. If it was painted so that only the tail was black then when you rotate that same controller; the rest of the mesh would move according to the gizmo. This is why it's important to refine the skin weights as botched skin weights heavily affect the animation stage and therefore can slow-down the process substantially. Typically, a basic skin weights map is produced once the mesh and skeleton have been 'skinned' or joined to each other which may be enough some of the time but - particularly with the legs and fine details - where there's dense geometry it's absolutely worth going over with a fine-tooth comb to ensure the right areas are being affected by the right controls.

To break down skin weights, here is a short video explaining them and showing how to alter basic skin weight maps.

* "Maya: Painting Skin Weights"(2019) by Uhr on Youtube: https://www.youtube.com/watch?v=cuaXDkbg4QA

![SkinWeights](https://github.com/ImTheCactus/Crow-Get-It-Game/assets/128340411/493229ff-7863-4674-bfac-a83ecc43038c)

## 3D Animation ##

A Maya scene set up should have the right lights, model rigged and positioned to face the Z-axis and have a frame rate of 30 frames a second with each animation cycle only lasting 30 frames (which is - you guessed it - one second long). It should also be noticed that the organisation of the files is the same as the layers. This is very helpful as it makes it simple to hide the three groups or not be able to move them around - particularly important when it comes to animating. Not only this, but when it comes to animating cycles like idling, walking etc, it's important that the frame on which it ends is the same as which it starts so that it transitions smoothly. It's clear in this old version of Cawson's idle animation that this layer of polish hasn't been applied but it's as simple as copying the first selected frames and pasting them in the last frame.

![CawsonIdleAnim](https://github.com/ImTheCactus/Crow-Get-It-Game/assets/128340411/ac3bb41d-8101-4715-88c6-b105aa109af6)

## Marketing ##

Summary here...