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