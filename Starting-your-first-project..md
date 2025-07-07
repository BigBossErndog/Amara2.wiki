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