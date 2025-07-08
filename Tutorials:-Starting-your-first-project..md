## Creator:createWorld

Upon creating a new project, provided you linked a code editor, you will be greeted by an ```index.lua``` file that looks like this:


```lua
-- Welcome to your new world

return Creator:createWorld({
    window = {
        width = 640,
        height = 360,
        virtualWidth = 320,
        virtualHeight = 180,

        screenMode = ScreenMode.Windowed,
        
        title = "Your Window Title"
    },

    onPreload = function(self)
        self.load:font("defaultFont", "fonts/PixelMplus10-Regular.ttf", 10)
    end,

    onCreate = function(self)
        self:createChild("Text", {
            font = "defaultFont",
            text = "Hello World!"
        })
    end,

    onUpdate = function(self, deltaTime)

    end
})
```

The table passed as the second argument to ```Creator:createWorld``` is your definition table used to define various aspects of your game. The ```World``` that this function creates in the first of the ```Nodes``` that you'll be dealing with in Amara2!

The ```window``` part of your definition table defines the properties of your game's window (particularly on desktop platforms where the window is an important part of the OS).

- ```width``` and ```height``` define the size of your window in desktop space.

- ```virtualWidth``` and ```virtualHeight``` are used to simulate a specified resolution and scale your game accordingly. Very useful for pixel art where you may want to simulate very low resolution reminiscent of old games consoles.

- ```screenMode``` defines how you game's window is presented. Your options are ```ScreenMode.Windowed```, ```ScreenMode.BorderlessWindowed```, ```ScreenMode.Fullscreen``` and ```ScreenMode.BorderlessFullscreen```. You can change the screen mode from any node, e.g: ```lua
self.world.screenMode = ScreenMode.BorderlessWindowed```

- ```title``` is used to set the title of your window.
- There are options for creating a transparent window to create interactive desktop elements such as: ```transparent```, ```alwaysOnTop``` and ```clickThrough``` - all of which are set with ```true``` or ```false```.

## onPreload, onCreate and onUpdate