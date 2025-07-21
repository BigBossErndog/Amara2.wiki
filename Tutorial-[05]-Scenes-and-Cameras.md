## Scenes

While you could add nodes directly to your world and structure your game from there, but a fantastic way to structure your game is by using Scenes! 

You can define the ```onPreload()```, ```onCreate()```, ```onUpdate()``` and ```onDestroy()``` function like any other node.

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
-- Loads the node in file "lua_scripts/scenes/Level1.lua" or a compiled "lua_scripts/scenes/Level1.luac".
Nodes:load("scenes/Level1")
```
You can now create it in your world's ```onCreate()``` function.

```lua
onCreate = function(self)
    self:createChild("Level1")
end
```

## Cameras

Scenes come with a camera system. Cameras allow you to control the view of the game.
A main camera comes already set up with each scene.

Here is an example of getting a camera to follow a sprite:

```lua
-- Inside your Scene's definition table.
onCreate = function(self)
    local playerSprite = self:createChild("Sprite",
        id = "playerSprite",
        texture = "myPlayerSpritesheet",
        onUpdate = function(self)
            -- Insert your player controls here.
        end
    })

    scene.camera:startFollow(playerSprite)
end,

onUpdate = function(self)
   if Keyboard:justPressed(Key.Space) then
       self.camera:stopFollow() -- Stop following the player.
   end
end
```

You can manipulate the view of the camera via the ```scrollX``` and ```scrollY``` properties.

e.g.
```lua
self.camera.scrollX = playerSprite.x
self.camera.scrollY = playerSprite.y

-- Alternatively you can make the camera focus on any node.
self.camera:focusOn(playerSprite)
```

You can also tween the ```scrollX``` and ```scrollY``` to move the camera. We will be learning more about tweening in a future tutorial.

```lua
self.camera.tween:to({
    scrollX = playerSprite.x,
    scrollY = playerSprite.y,
    
    -- You can do the same for zoom.
    -- zoom = 2.5,

    duration = 1, -- 1 second duration.
    ease = Ease.SineInOut
})
--- This will glide the camera to the player's position in one second.
```

## Transitions
You will need to transition between your various scenes using Transitions.
Transitions are the various ways to switch between scenes.

One such transition is a fade-in / fade-out transition, which you can do using the "FillTransition" node!

```lua
onUpdate = function(self)
    if self.props.levelComplete && not self.props.transitioning then
        self:createChild("FillTransition", {
            color = Colors.Black,
            fadeIn = 1, -- Take 1 second to fade in.
            fadeOut = 1, -- Take 1 second to fade out.,
            interim = 0.5, -- Pause for half a second before switching scene.
            next = "Level2" -- Create the "Level2" scene, assuming you've already loaded it in via Nodes:load().
        })
        self.props.transitioning = true
    end
end

```


[Click here for Tutorial [06] Sprites and Animations](https://github.com/BigBossErndog/Amara2/wiki/Tutorial-%5B06%5D-Sprites-and-Animations)