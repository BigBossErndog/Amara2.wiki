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
        
        title = "${Window_Title}"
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

The table passed as the second argument to ```createWorld``` is your definition table used to define aspects of your game.

The ```window``` part of your 

```width``` and ```height``` define the size of your window in desktop space.


```virtualWidth``` and ```virtualHeight``` are used to simulate a specified resolution and scale your game accordingly. Very useful for pixel art where you may want to simulate very low resolution reminiscent of old games consoles.


```screenMode``` defines how you game's window is presented. Your options are ```ScreenMode.Windowed```, ```ScreenMode.BorderlessWindowed```, ```ScreenMode.Fullscreen``` and ```ScreenMode.BorderlessFullscreen```. You can change the screen mode from any node, e.g: ```lua
self.world.screenMode = ScreenMode.BorderlessWindowed```
