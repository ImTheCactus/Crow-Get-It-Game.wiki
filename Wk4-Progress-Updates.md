For this exercise, fill out the following information. It’s formatted as a scrum meeting so that they double as minutes and as preparation for the scrums themselves if individuals feel uncomfortable speaking up. Like any and all parts of the game development project - it is assessed. So be sure to provide plenty of detail and provide lots of examples. Include screenshots to illustrate your points clearly. Think of it as an expanded scrum showing your processes!

> This page is incomplete. The following information needs to be fulfilled.

## Sprint: Getting characters to move ##

_**Name:**_ Emily Bullock

_**Date Submitted:**_ 26/03/2023

_**What I’ve been working on…**_

This week I started off by sketching the NPCs and player models in my sketch book. In class (the previous week), we had decided that the NPCs would be animal representatives of us devs. Jacinta wanted to be a raccoon, Shiona a fox, Zac a gecko and I opted for a bear.

To start off I decided to model a low-poly bear and learn to rig a quadruped I used my NPC turnaround sketches and imported them into the Maya files. From there, I began to model a rudimentary bear. Afterwards, I started to create joints in the shape of a spine, then forelegs and hindlegs. Next I skinned the rig so now the joints affected the model. I followed this tutorial (https://www.youtube.com/watch?v=Qunol1EYdd8) which was very informative throughout this whole process - particularly in my learning of creating IK controls. The following step was adding said controls which I designed to look the same in the video. I noticed during the tutorial, the guy mentioned skin-weights and so I looked into it.

Which lead me to this brief tutorial (https://www.youtube.com/watch?v=cuaXDkbg4QA), it was here that I learnt what skin weights were and how to change them. Afterwards, I adjusted the skin weights particularly the leg controls which would poorly warp the stomach area of the model. It was there I learnt the importance of adding additional tries around joints so that it warps smoothly. Because the art style is low-poly, it makes the stomach look really bad when posing the bear. It would also help if the legs were more out of the body rather than tucked in directly under the body.

I think in the end I’ll have to redo the bottom half of this model to apply the improvements but for a first time attempt for modelling and rigging a quadruped - I’m quite happy with my job.

![Rig WIP](https://user-images.githubusercontent.com/128340411/229288520-20bf3e6e-f697-4e6f-884d-67b5f02594da.png)

![Shiny Bear Sample](https://user-images.githubusercontent.com/128340411/229288557-85601fcc-f665-43fc-bc94-c37a1d6ec514.jpg)

![Matte Bear Sample](https://user-images.githubusercontent.com/128340411/229288574-c3fe14c1-3d04-41de-bf11-aff2a524f09b.jpg)

_**What I’m doing next…**_

This coming week I’ll be working on modelling, texturing and rigging Cawson the crow (Player’s model), while my second priority will be doing the same for Mush the racoon as they’re the first intractable NPC. They will be a part of the first 5 minute experience and introduction to the game. Their quest will teach players the controls and introduce them into the environment.

_**Anything blocking me…**_

At this stage there is nothing blocking me.

***

_**Name:**_ Jacinta Wilson

_**Date Submitted:**_ 26/03/2023

_**What I’ve been working on…**_

This week I was working on the development of the NPCs and the very first fetch quest which would introduce out player to Crow Get It. I created a side profile of Mush the raccoon as it was NPC I created concept art for before the project began. With the fetch quest I have detailed how the player will move through the tutorial phase of the game, letting the player choose if they want to learn mechanics by themselves or explore first.

_**What I’m doing next…**_

Type here...

_**Anything blocking me…**_

***

_**Name:**_ Shiona Limerick

_**Date Submitted:**_ 1/04/2023

_**What I’ve been working on…**_

This week I began working on the basic concepts for Cawsons design, the main character for the game, I started off with some basic sketches of the character. I then shared these sketches with Emily, Jacinta, and Zac for approval. Afterwards, I developed a rough 3d digital model on Zbrush using my sketch as a reference to help flush out the character a bit better in a 3D space. This model was then turned into a turnaround via screenshots (front, back, right, left, top and bottom). These were then handed off to Emily so they could help as a general reference to help when she’s modelling the final model for Cawson.
I also established a group-accessible Pinterest board that anyone in the group can add to that acts as our mood board for the game.
I also created a basic bird’s eye view concept map for the environment of the game map. This was to help with figuring out the basic layout of the map and allow for changes and improvements to be discussed during our next meeting.
![](https://cdn.discordapp.com/attachments/1073097966639927319/1095166555609899088/conceptcawson.png)
![](https://cdn.discordapp.com/attachments/1073097966639927319/1095166555333070969/turn1.png)
![](https://cdn.discordapp.com/attachments/1073097966639927319/1095166555026890843/turn_2.png)
![](https://cdn.discordapp.com/attachments/1073097966639927319/1095166556012544060/image.png)

_**What I’m doing next…**_

This week I am going to be working on different ground-level environment concept sketches to help a) flush out the environment a bit better, and b) to help Emily when she begins modelling the environment. 
I will also be creating a consistency document to help with polycount limits and colour pallets.
And if I have time, I want to work on potentially flushing out the Queen bee NPC quest.

_**Anything blocking me…**_

Nothing is blocking me at this stage😊

***

_**Name:**_ Zac Taylor

_**Date Submitted:**_ 2/4/23

_**What I’ve been working on…**_

This week I fixed the movement script so the character can jump, the amount of times a character can jump before hitting the ground can also be either changed manually in the editor or by adding an item in the future that can increase this value. I have also created a new interaction script this week that can pair with other objects allowing our player to press the "E" key to do specific actions like talk to people or pick up items etc. for now the scene has a cube which just tells the log that its working. last i made it so our player camera wont clip through items from a specific layer down. because this feature is layer based, we can make it move from walls, but be unobstructed by foliage 

_**What I’m doing next…**_



_**Anything blocking me…**_

I think the next step will be to add in the characters with diologue into a dev scene so we can make the interactions work, we can also add in the items that they need to progress diologue which will require an inventory system. so to get all of this done i will need the 3d files and diologue from Emily and Jacinta respectively.