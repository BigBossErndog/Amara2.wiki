## Sprites

Sprites will probably be the key building block for all your games. It will be used for your player, enemies and so much more!

Sprites require a texture to be loaded in, whether it be an image or a spritesheet.

For example, in your ```Scene``` or ```World``` definition table:

```lua
onPreload = function(self)
    -- This will look for "assets/textures/myImage.png".
    self.load:image("myImage", "textures/myImage.png")

    -- This will look for "textures/mySpritesheet.png" and split it into 32x32 pixel frames.
    self.load:image("mySpritesheet", "textures/mySpritesheet.png", 32, 32)
end,
```
Once loaded you can then create your Sprite!

```lua
onCreate = function(self)
    self:createChild("Sprite", {
        texture = "myImage"
    })
end
```

## Frames and Animation

If you're using a spritesheet, you can set the frame for your sprite.
The first frame in the top left starts at 1.

``` lua
onCreate = function(self)
    local mySprite = self:createChild("Sprite", {
        texture = "mySpritesheet",
        frame = 2 -- Set to the 2nd frame.
    })

    mySprite.frame = 3 -- Set to the 3rd frame.
end,
```

You will also want to animate your sprites! You can do so from wherever in your program, and will stay loaded and accessible from anywhere in the ```World``` you load them in.

You can even create animations before you load the spritesheets they are for. 
They will work for any spritesheet with that name, so if you decide to load in a different texture and swap out under the same name the same animation will without you needing to do anything!

```lua
onPreload = function(self)
    -- Add your animation before or after the spritesheet it is for is even loaded in!
    self.animations:add({
        -- First set a key:
        key = "waveHello",

        texture = "myPlayerSpritesheet",

        -- For the same animation across multiple textures:
        -- textures = { "spritesheet1", "spritesheet2", "spritesheet3" },

        frames = { 1, 2, 3, 4 },

        -- Or you can do the following:
        startFrame = 1,
        endFrame = 4,

        -- Or even:
        startFrame = 1,
        numFrames = 4,

        frameRate = 12, -- In frames per second.

        loop = true, -- Loops the animation back to start once finished, forever.
        -- or 
        repeats = 3 -- Sets the number of times the animation will repeat.
    })

    -- You can also create single frame animations if you want to assign a string key to a frame.
    self.animations:add({
        key = "squat",
        texture = "myPlayerSpritesheet",
        frame = 5
    })

    -- Load a texture in before or after creating animation.
    self.load:spritesheet("myPlayerSpritesheet", "player/myPlayerSpritesheet.png", 64, 32)
end,
```

Then you would use the animations on your sprites:

```lua
onCreate = function(self)
    local mySprite = self:createChild("Sprite", {
        texture = "mySpritesheet",

        animation = "waveHello" -- set initial animation.
    })

    mySprite:animate("waveHello") -- play an animation.

    -- You can also do:
    mySprite.animation = "waveHello"
end,
```

You can also tie a callback to fire once the animation ends (provided the animation isn't looped).

```lua
onCreate = function(self)
    local mySprite = self:createChild("Sprite", {
        texture = "mySpritesheet"
    })
    mySprite:animate("waveHello"):whenDone(function(self)
        self:animate("dance") -- Sprite will wave hello and then dance.
    end)
end
```

[Click here for Tutorial [07] Actions and Tweens](https://github.com/BigBossErndog/Amara2/wiki/Tutorial-%5B07%5D-Actions-and-Tweens)