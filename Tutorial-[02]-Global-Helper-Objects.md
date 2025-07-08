Before we get into the tutorial I wanted to introduce you to your global helper objects that you will be interacting with throughout your games. They are recognized as their names are capitalized, and are accessible from anywhere in your project.

- ```Creator``` is the master object that holds and manages your game, and is the object responsible for creating your ```Worlds``` with ```Creator:createWorld```.

- ```Nodes``` holds all your ```Node``` definitions. You will use this to define all your custom nodes.

- ```Scripts``` is used to manage all your non-node-related Lua scripts. Use functions such as ```Scripts:run("script path or key")``` to execute a Lua script, or ```Scripts:load("script key", "script path")``` to load a script.

- ```System``` holds all the functions used to interact with the OS with functions such as ```System:readFile()``` and ```System:writeFile()```. There will be a dedicated tutorial on ```System``` later.

- ```Keyboard``` is used to handle all your keyboard input.

- ```Gamepads``` is used to handle all your gamepad input.

[Click here for Tutorial [03] Creating and Defining Nodes](https://github.com/BigBossErndog/Amara2/wiki/Tutorial-%5B03%5D-Creating-and-Defining-Nodes).