For this exercise, fill out the following information. It’s formatted as a scrum meeting so that they double as minutes and as preparation for the scrums themselves if individuals feel uncomfortable speaking up. Like any and all parts of the game development project - it is assessed. So be sure to provide plenty of detail and provide lots of examples. Include screenshots to illustrate your points clearly. Think of it as an expanded scrum showing your processes!

> This page is incomplete. The following information needs to be fulfilled.

## Sprint: Getting characters to move (Continued...) ##

_**Name:**_ Emily Bullock

_**Date Submitted:**_ 19/04/2023

_**What I’ve been working on…**_

This past week I worked on polishing the animation for Cawson. Each of his four animations are complete. I've also fixed his jaw. In the GIFs in my last week's report you can't see that the bottom beak actually slide to Cawson's right hand side. Realistically, the tips of the beaks are meant to align with each other. Not sure why but the joints of the rig that lead up to the beak joints had some subtle rotations so I had to set them back to zero.

Idle:

![CawsonIdle](https://user-images.githubusercontent.com/128340411/233030067-29d2173c-0078-4ead-b265-b0aa316eef95.gif)

Walk:

![CawsonWalk](https://user-images.githubusercontent.com/128340411/233030096-19112631-aca4-4383-a278-0eceecaf7f32.gif)

Jump:

![CawsonJump](https://user-images.githubusercontent.com/128340411/233030115-57b3f842-c915-4de4-b655-7c689dfcef18.gif)

Peck:

![CawsonPeck](https://user-images.githubusercontent.com/128340411/233030132-8469b9af-5322-47c3-b017-d67991398911.gif)

I also started work on modelling environmental props such as trees. Each of my chosen models for the trees are exported as FBX and then I began to try to use them as a custom tree prefab in Unity so that I could paint them onto the terrain. I've managed to get them to a point where the trees appear with the base of the trunk flush to the ground where-as previously the tree would appear half-way through the ground. This was the result of anchor in Maya set to the default central position of the model before exporting said model. However, it does make me wonder if it's worth making excess geometry for below the surface so that if trees are placed on a hill, the underside of the trunk isn't visible.

These are all the various experimental trees that I made to play with shapes. I focussed on two species - pine and oak.

![All Trees](https://user-images.githubusercontent.com/128340411/233035975-eae91b11-565e-4822-82b9-dc52c497c9a1.jpg)

These are the trees I chose to refine for brushes:

![Selected Trees](https://user-images.githubusercontent.com/128340411/233034280-754c31a2-6799-4373-bfce-88efb7a4e3d1.jpg)

_**What I’m doing next…**_

My goal for this week is to work more on the environmental props. I also need to prep re-oriented character models in Unity so they textures are all there and the animations have been set-up. Then export these as Unity packages for Zac.

_**Anything blocking me…**_

Right now I'm experiencing the effects of COVID-19 so my productivity will be decreased till I'm at a point where I can think clearly. For instance that's why this progress update report was submitted a few days late on a Wednesday rather than the Sunday of the correct week. In terms of my tasks, I don't think there is anything stopping me at this point.

***

_**Name:**_ Jacinta

_**Date Submitted:**_ 23/4/23


_**What I’ve been working on…**_

Unfortunately I didn't get much done this week so I'm disappointed with the lack of progress from my end. I sketched out the interaction scenes and turnarounds. I did a small sketch idea of choc chips burrow and also sketched out some quest items but none of high quality. I also did some more stuff with the quest icons.
![](https://cdn.discordapp.com/attachments/1084797081849430026/1099213577644167318/Screenshot_2023-04-22_at_2.01.49_pm.png)
![](https://cdn.discordapp.com/attachments/1084797081849430026/1099706962385588314/Screenshot_2023-04-23_at_10.40.52_pm.png)
![](https://cdn.discordapp.com/attachments/1084797081849430026/1099706962570121287/Screenshot_2023-04-23_at_10.40.57_pm.png )

_**What I’m doing next…**_

Next week I am going to work on a map for the game that will include the forest, farm and city. I want to work on a title screen as well as buttons for the menus. There will also be some animation effects that I would like to do and if i have time i want to digitise the interaction sketches I did the past week. 

_**Anything blocking me…**_

The only thing blocking me at this moment is myself. I've been busy with other units and need to prioritise my time better :(

***

_**Name:**_ Shiona Limerick

_**Date Submitted:**_ 24/04/2023

_**What I’ve been working on…**_

This week I focused exclusively on the concept work for the environment since Emily was moving on to sculpt the environment models and needed them. so they became my main priority. the first did a small turnaround sketch of the first quest NPC Mushs' dwelling as well as a quick Pov illustration. I then did 4 Pov environment shots: the river, boss area, entrance to the corn maze and a basic forest concept. two of these I coloured roughly to test out our colour pallet to see how they all work together. I also drew a small concept idea for Clawson's dwelling. Finally, I did some work trying to narrow down the font style of the game creating a mood board and making some logo ideas.
![](https://cdn.discordapp.com/attachments/1073097966639927319/1100023277151334451/Mush.jpg)
![](https://cdn.discordapp.com/attachments/1073097966639927319/1100023276845146122/Concept_illustrations.jpg)
![](https://cdn.discordapp.com/attachments/1084791405119016991/1095640045064560661/image.png)
![](https://cdn.discordapp.com/attachments/1073097966639927319/1100025923635519529/image.png)
![](https://cdn.discordapp.com/attachments/1084791405119016991/1095650081501347910/Logo1.png)
![](https://cdn.discordapp.com/attachments/1084791405119016991/1095650082206007346/Logo1nobackground.png)

_**What I’m doing next…**_

This week I'm going to reorganise the interest board into sections so we can more easily add things into the corresponding sections for environment, characters, shaders, and material ideas. I will also be finalizing the 2 remaining dwelling designs for Chip and Cawson. I also aim to start modelling the dwellings for the map in Maya.

_**Anything blocking me…**_

nothing is blocking me currently.

***

_**Name:**_ Zachary Taylor

_**Date Submitted:**_ Type here...

_**What I’ve been working on…**_

This week I wanted to continue on the scripting for the interaction but was unable to continue where i left off. from here I went to upload the cawson model to create the prefab for them but the model animations werent quite ready so i tested it with mush. upon upload we discoverd that the models z axis needs to face the forwards direction on the model for the code reguarding the camera to work smoothly so we promptly changed that.

_**What I’m doing next…**_

I will be working on importing the new cawson model and be uploading the animations to it.

_**Anything blocking me…**_

the only thing is getting the correct orientation for the models.
