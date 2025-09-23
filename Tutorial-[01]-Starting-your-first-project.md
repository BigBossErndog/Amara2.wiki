## Fore message
Welcome to my tutorial! Hopefully this will get you started with Amara2!
These tutorials may not cover everything that's available in Amara2, so if there's anything specific you'd like to learn about head over to the [Discord server](https://discord.gg/wEfZN8zGnT) and ask away!

## Creator:createWorld()

Upon creating a new project (provided you linked a code editor to Amara2) you will be greeted by an ```index.lua``` file that looks like this:


```lua
-- Welcome to your new world

Creator:createWorld({
    -- This is your definition table.
    window = {
        width = 640,
        height = 360,
        virtualWidth = 320,
        virtualHeight = 180,

        screenMode = ScreenMode.Windowed,
        
        title = "Your Window Title"
    },

    onPreload = function(self)
        -- Load your assets here.
        self.load:font("defaultFont", "fonts/PixelMplus10-Regular.ttf", 10)
    end,

    onCreate = function(self)
        -- Typically you'd create stuff here.
        self.get.myText = self:createChild("Text", {
            font = "defaultFont",
            text = "Hello World!"
        })
    end,

    onUpdate = function(self, deltaTime)
        -- Typically you'd put your game logic here.
    end
})
```

The table passed as the second argument to ```Creator:createWorld()``` is your definition table used to define various aspects of your game. The ```World``` that this function creates in the first of the ```Nodes``` that you'll be dealing with in Amara2!

The ```window``` part of your definition table defines the properties of your game's window (particularly on desktop platforms where the window is an important part of the OS).

- ```width``` and ```height``` define the size of your window in desktop space.

- ```virtualWidth``` and ```virtualHeight``` are used to simulate a specified resolution and scale your game accordingly. Very useful for pixel art where you may want to simulate very low resolution reminiscent of old games consoles.

- ```screenMode``` defines how you game's window is presented. Your options are ```ScreenMode.Windowed```, ```ScreenMode.BorderlessWindowed```, ```ScreenMode.Fullscreen``` and ```ScreenMode.BorderlessFullscreen```.

- ```backgroundColor``` sets the color of the background. You can use the ```Colors``` enum (e.g. ```Colors.Red```, ```Colors.Cyan```) or a hex color string (e.g. ```"#FF0000``` for red).

- ```title``` is used to set the title of your window.
- There are options for creating a transparent window to create interactive desktop elements such as: ```transparent```, ```alwaysOnTop``` and ```clickThrough``` - all of which are set with ```true``` or ```false```.

You can change any of these properties at any time, from any node. Every node has a property that references the world it is part of.
e.g.
```lua
self.world.screenMode = ScreenMode.Fullscreen
```

## onPreload, onCreate and onUpdate

Every ```Node``` has three main functions that you will be frequently using, and your ```World``` is no exception. Define them as part of your Node's definition table.

- ```onPreload``` is called when your Node is loaded in. You can use this function to load in assets.
- ```onCreate``` is called when your Node is created, use this function to create child nodes for various elements of the game.
- ```onUpdate``` is called every frame, use this function for your ongoing game logic such as player controls.

Also take note of ```onDestroy``` which is called when your Node is destroyed. You can place any clean-up tasks in this function, but be aware that child nodes are automatically destroyed when their parent is destroyed.
```lua
onDestroy = function(self) -- Add this to any node's definition table.
    -- Put any cleanup code here.
end
```

Destroying your world will close your entire game.
```lua
self.world:destroy() -- Destroying the world will close the entire game.
```

You now have your world and you can begin making your first game!

[Click here for Tutorial [02] Global Objects](https://github.com/BigBossErndog/Amara2/wiki/Tutorial-%5B02%5D-Global-Helper-Objects)