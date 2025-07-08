## Creating Child Nodes
Every ```Node``` in your game is to be created as a child of your ```World`` node, in a big World Tree of nodes being children of other nodes.

For example in your World's ```onCreate``` function you'd create a sprite like this:

```lua
onCreate = function(self)
    local mySprite = self:createChild("Sprite", {
        texture = "mySpritesheet"
    })
end
```

You could then create child nodes of your Sprite. For example, adding sprites to another sprite will attach them to the base sprite and they will all move around and rotate together.

```lua
onCreate = function(self)
    local mySprite1 = self:createChild("Sprite, {
        texture = "mySpritesheet"
    })

    local mySprite2 = mySprite1:createChild("Sprite", {
        texture = "mySpritesheet",
        x = 100
    })
    
    -- mySprite2 is now attached to mySprite1!
    -- It will now be attached 100 pixels to the right of mySprite1
end
```