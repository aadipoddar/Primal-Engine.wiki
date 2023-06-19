![image](https://user-images.githubusercontent.com/83405769/219343200-cc88b151-ca5c-40bd-a27b-ab0d8e164a2e.png)

The Game Engine itself is a static Library written in C++ and it will provide all the functionalities that is needed to run a game.
The Level Editor is written in C# and WPF.

The Engine will be completely independent of the level editor.

A DLL (Dynamic Link Library) is needed to facilitate the communication between the two.

There is also the game code that we need to write in C++ which is basically scripts that we can attach to game objects when we are making the game in Level Editor