For this exercise, fill out the following information. It’s formatted as a scrum meeting so that they double as minutes and as preparation for the scrums themselves if individuals feel uncomfortable speaking up. Like any and all parts of the game development project - it is assessed. So be sure to provide plenty of detail and provide lots of examples. Include screenshots to illustrate your points clearly. Think of it as an expanded scrum showing your processes!

> This page is incomplete. The following information needs to be fulfilled.

## Sprint: Getting characters to move (continued...) ##

_**Name:**_ Emily Bullock

_**Date Submitted:**_ 02/04/2023

_**What I’ve been working on…**_

This work I worked on the modelling, texturing and rigging process for two characters - Cawson the crow and Mush the racoon. Cawson's model will be for the player to control and therefore needs better and more in-depth controls for precise animation. This model will be consistently under scrutiny (since it will be in the camera's view at all times) so it's worth putting in the extra time and details to make sure it works regardless of the scenarios. Of the two models I worked on this week, Cawson was the first.

The process of learning model and rig wings was fascinating. I learnt there are so many ways to do it but ultimately (due to low-poly limitations), the best option was to make the wings a solid object rather than many separate feathers like many artists had done. This meant that it was necessary to increase loops along the feathers to ensure that when rigging, they could contort into necessary poses. Such a necessary pose could be sitting with wings tucked at the side or when jumping, the wings may flap as a way to boost themself upwards.

To handle the wings I followed this simple tutorial: https://www.youtube.com/watch?v=ZTDSZ5s8tQo. Whereas the rest of the body I still relied on https://www.youtube.com/watch?v=Qunol1EYdd8 as I still haven't learnt the full process. However, I have learnt the differences between the "Single-chain solver" (SC) IK handle and the "Rotate-plane solver" (RP) IK handle. The difference being RP is good for knees and elbows. It allows for two separate joints within the same chain to move towards or apart from each other while the joint(s) inbetween move accordingly to that and the pole vector. In the instance of a knee, the pole vector would be in front of the knee as it directs where said knee should bend. Compared to a SC IK handle which can rotate but the any joints inbetween would move alongside the affect joint. This IK handle is handy for things like feet or hands as they need to remain adjoined to the leg or wrist. If you move the arm or leg, the hand or foot moves along with it.

This week I also worked on the Mush the raccoon NPC. Initially, it was rather tricky because I hadn't had a sketch to best show their face from directly the front. With help from Jacinta and her sketches, I was able to model the character to a point that we're content with. In class, we plan to polish it to ensure the tired personality comes across well in their basic expression. I also forgot to model the tail sticking straight out and as a result have learnt the repercussions. Because of this, the tail allows for minimum movement before contorting in undesired ways. This maybe something I need to revisit in this model. Otherwise, it is satisfactory because I can't imagine a time that fits the NPC's personality in which their tail would be more expressive or moving beyond its current limit.

I also learnt that Mush has a kid. The model for the currently unnamed child is mostly proportionately scaled down from Mush. The main difference being the ears are larger, as are the eyes and puffy cheeks to go along these enlarged features. Jacinta and I decided to make these changes to make it clear that this character is a child and therefore more expressive.

![Cawson WIP 1](https://user-images.githubusercontent.com/128340411/229355455-874e208b-5b61-4597-a9b6-1b3ba93b6dcf.PNG)

![Mush WIP 2](https://user-images.githubusercontent.com/128340411/229355468-791964a8-5f78-4fc4-82b5-2fdde536d07a.PNG)

_**What I’m doing next…**_

My assigned tasks for this upcoming week are to begin animations for the already designed characters. This includes the Cawson the crow, Mush the raccoon and Choc "Chip" the bear. In terms of what animations I need to complete for each character, the NPCs require one idle animation each. Perhaps in future (if there is enough time) there maybe specific cutscene animations like Mush crawling over a log. However, for the player there are four acts I need to animate; idling, walking, jumping and a peck attack. This coming week I only need to do super simplistic animations so that Zac can test how to implement animations into a Unity scene.

_**Anything blocking me…**_

There is nothing blocking me at this time.

***

_**Name:**_ Jacinta Wilson…

_**Date Submitted:**_ 17/4/23…

_**What I’ve been working on…**_

This week I have been working on developing the NPCs more. I've concepted and finalised the designs of the NPCs and further developed the personalities of each. The second quest including the other two NPC’s Choc Chip and Queenie involves the retrieval of some honey!
![](https://cdn.discordapp.com/attachments/1084791405119016991/1097354267817426944/final_npc.png)
![](https://cdn.discordapp.com/attachments/1084791405119016991/1097354268090048594/npc_development.png)
![](https://cdn.discordapp.com/attachments/1084791405119016991/1097354268408811600/quest_icon_brainstorming.png)
_**What I’m doing next…**_

Next I will continue working on the NPCs and the quest icons. I Will fully develop the quests for each NPC and make the asset list for Zach

_**Anything blocking me…**_

Nothing is blocking me at the moment

***

_**Name:**_ Shiona Limerick

_**Date Submitted:**_ 02/04/2023

_**What I’ve been working on…**_

This week I began working on concept art for the environment. I have one completed one that is of the queen bee's dwelling. And I also finalized the game's colour pallet with Emily to help with keeping things consistent in the long run. I’ve also begun working on some logos and fonts for the game though nothing has been finalised yet.

![](https://cdn.discordapp.com/attachments/1084796914182131785/1091676384998477864/D5CFA78C-C12E-4D20-AACA-A5C5E9D24E3E.jpg)

_**What I’m doing next…**_

I’m going to be continuing to work on the concept stuff for the environment and NPC dwellings. though I'm going to begin focusing mainly on the stuff for the first quest such as Mush's dwelling and environment concepts from Cawson's POV, as well as the logos and fonts.

_**Anything blocking me…**_

There is nothing blocking me at the moment

***

_**Name:**_ Zac Taylor

_**Date Submitted:**_ 2/4/23

_**What I’ve been working on…**_

This week I fixed the movement script so the character can jump, the amount of times a character can jump before hitting the ground can also be either changed manually in the editor or by adding an item in the future that can increase this value. I have also created a new interaction script this week that can pair with other objects allowing our player to press the "E" key to do specific actions like talk to people or pick up items etc. for now the scene has a cube which just tells the log that its working. last i made it so our player camera wont clip through items from a specific layer down. because this feature is layer based, we can make it move from walls, but be unobstructed by foliage 

_**What I’m doing next…**_

next week my plans are to get the interact sripts to talk to each other so we can aply it to the diologue. If I have time I would also like to try set up some cell shading from the shadergraphs

_**Anything blocking me…**_

I think the next step will be to add in the characters with diologue into a dev scene so we can make the interactions work, we can also add in the items that they need to progress diologue which will require an inventory system. so to get all of this done i will need the 3d files and diologue from Emily and Jacinta respectively.


