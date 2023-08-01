This page explains the naming standards in all areas of the project.

> This page is incomplete. The following information needs to be fulfilled.

## Code Standards ##

**Pascal Case** will be used for functions, methods and classes. For instance;

* void PlayerInteract()
* MovePlayer()

**Camel Case** will be used for variable naming, and variables will always be declared at the top of the page. For instance;

* public bool isGrounded
* public float moveSpeed

## Commenting ##

Commenting the code will follow these conventions:

* Always start the comment the line above the corresponding code.
* Proper punctuation within the code where acceptable ("doesn't", "aren't", "moveSpeed").
* Capital letters to start the comment and full stop at the end.

For instance; //Code below doesn't work.

## Asset Naming ##

Assets (including files like FBX exports, scripts, prefabs and materials) will use Pascal Casing and the following conventions.

* No spaces between words.
* Avoid the addition of unnecessary descriptors.

For instance, rather than referring to a 'curvy tree', refer to it as 'tree1'. In cases where there's a model with similar variants like a curvy pine tree and a curvy birch tree, then both curvy tree would have the same number but different words. The trees would be called PineTree1 and BirchTree1. (In this case, 1 was simply a random number and not what those model's/prefab's numbers truly are.

For instance;

* PlayerMovement (Script)
* BirchTree1 (Model/Prefab)
* BirchTrunk (Material)