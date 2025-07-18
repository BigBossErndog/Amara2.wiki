## Scenes

While you could add nodes directly to your world and structure your game from there, a fantastic way to structure your game is by using Scenes!

Here is an example of creating a scene.

e.g. A scene defined in the file *"lua_scripts/scenes/Level1.lua"*

```lua
Nodes:define("Level1", Scene, { -- Extending the Scene node to create Level1
    onPreload = function(self)
        self.load:spritesheet("myPlayerTexture", "myPlayer.png", 32, 32)
    end,
    
    onCreate = function(self)
        self:createChild("Sprite", {
            id = "player",
            texture = "myPlayerTexture"
        })
        
        self.camera:startFollow(self:getChild("player"))
    end
})
```

You can then add this scene to the world.

First load your scene node into the game. You can do so from anywhere, such as your ```index.lua```.

```lua
Nodes:load("scenes/Level1") -- Loads the node in file "scenes/Level1.lua" or a compiled "scenes/Level1.luac".
```
You can now create it in your world's ```onCreate()``` function.

```lua
onCreate = function(self)
    self:createChild("Level1")
end
```

## Cameras

Scenes come with a camera system.