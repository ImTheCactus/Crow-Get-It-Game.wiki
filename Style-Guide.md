This page provides an insight into the design considerations across the game and any developments in style along the line.

> This page is incomplete. The following information needs to be fulfilled.

## Mood ##

The overall mood of _Crow Get It_ is to be a calm, relaxing game. Something you can play when you want to time out. This game is inspired by games that share similar styles to _Animal Crossing: New Horizon_ or any of its predecessors. This particular _Animal Crossing_ influences aesthetic style whereas the whole franchise influences the play style.

![ACNH Night](https://user-images.githubusercontent.com/128340411/229285349-d3802324-6106-4ec7-b31f-bfcc9d737dcd.jpg)

## Colour palette ##

To achieve this mood, a creamy palette with warm undertones will work effectively.

![Colour Moodboard](https://user-images.githubusercontent.com/128340411/229331949-983e981c-9ef2-48a8-a3bc-fd851f231a60.png)

## Tri limitation ##

* Environment Map = ??? Tris
* Player Model = 2000 Tris
* NPC Models = 1000 Tris
* Environment Props = 500 Tris
* Quest Props = 200 Tris

The reason we have chosen to spread out the tri count into a tier list instead of them all fitting into one category is that while we want a low poly style for our game low poly models can prove to be quite finicky during things like animation. We have tiered the polycount based on both the movement the model is expected to endure, as well as the overall size of the model.

At the top of list we have the player model since it will be doing the most movement and will also be in the players' vision constantly therefore, he needs to look and run smoother than the other game elements. Anything seemingly 'off' about the model will be instantly noticeable by the player. To ensure this doesn't happen, we put the model at 2000 tris.

Next, we have the NPC models that will be expected to move a little - not as much as the player model. Also as they won't be constantly viewed by the player and are quite large. Due to these reasons, we can afford the lower amount of 1000 Tris.

The following tier is the environment props. These models will be experiencing no movement and as such, vertices won't pop out randomly and we can use a lower polycount of 500 Tris.

Finally, the quest props are the smallest props in the game and are items the player can acquire for or from the various quests. Due to their relative scale, they have the lowest polycount of 200 Tris. 

The mood boards below indicate the visual style for the respective categories and how they may look with their tri limitations.

**NPC Mood Board:**

![NPC MoodBoard](https://user-images.githubusercontent.com/128340411/229332645-86016de0-61b4-4b2c-8118-8a53b65ace43.png)

**Environment Mood Board:**

![Environment MoodBoard](https://user-images.githubusercontent.com/128340411/229330633-5e5f0422-a390-4b0c-96d8-2e67e9aec0b4.png)

Official Pinterest Collab Board:
https://pin.it/6GAPaFS

## Shape language ##

Similarly to Animal Crossing, a rounded shape language will be used, however, with the twist of the designs being low-poly. The models and props will not have texture sheets but consist of flat colours across the tris.

## Fonts ##

The font we decided to use for our game was designed by Jacinta. we have 2 main fonts one for regular text and one for Quests and titles.

Regular font:

![](https://cdn.discordapp.com/attachments/1073097966639927319/1100275168674324520/image.png)

Quest and title font:

![](https://cdn.discordapp.com/attachments/1073097966639927319/1100275414200492032/image.png)

Font Mood board:

![](https://cdn.discordapp.com/attachments/1073097966639927319/1100025923635519529/image.png)

## Logos ##

we have two logos one for the game and one for the company.

Game Logo:

![](https://cdn.discordapp.com/attachments/1073097966639927319/1100277914253148212/image.png)

The final logo was completed and designed by Jacinta

The logo prototypes and development:

![](https://cdn.discordapp.com/attachments/1073097966639927319/1100317513583186030/image.png)

Done by both Shiona and Jacinta

Company Logo:

![](https://cdn.discordapp.com/attachments/1084791405119016991/1100306185049083964/image.png)

The final logo was compleated and designed by Shiona

logo prototypes and development:

![](https://cdn.discordapp.com/attachments/1073097966639927319/1100315829360406600/image.png)

Done by Shiona


