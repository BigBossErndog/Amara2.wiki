## Creating Child Nodes
Every ```Node``` in your game is to be created as a child of your ```World``` node, in a big World Tree of nodes being children of other nodes.

For example in your World's ```onCreate``` function you'd create a sprite like this:

```lua
onCreate = function(self)
    self.get.mySprite = self:createChild("Sprite", {
        texture = "mySpritesheet"
    })
end
```

You could then create child nodes of your Sprite. For example, adding sprites to another sprite will attach them to the base sprite and they will all move around and rotate together.

```lua
onCreate = function(self)
    self.get.mySprite1 = self:createChild("Sprite, {
        texture = "mySpritesheet",

        sayHello = function(self)
            print("Hello from " .. self.id .. "!")
        end
    })

    self.get.mySprite2 = self.get.mySprite1:createChild("Sprite", {
        texture = "mySpritesheet",
        x = 100,

        sayBye = function(self)
            print("Bye from " .. self.id .. "!")
        end
    })
    
    -- mySprite2 is now attached to mySprite1!
    -- It will now be attached 100 pixels to the right of mySprite1
end
```

## Node Props

You may want to attach properties to your node. You can use ```props``` for that! 

Any property can be retrieved with the ```get``` member.

```lua
local myPlayer = self:createChild("Sprite", {
    props = {
        health = 100
    }
})

print(myPlayer.get.health) -- prints "100"

myPlayer.get.health = myPlayer.get.health - 10 -- Remove 10 health

if myPlayer.get.health <= 0 then
    myPlayer.get.isDead = true -- Adding a new property
end
```

## Destroying a Node
You can destroy a ```Node``` to obliterate it (and also its children) from existence. It will be removed automatically from its parent's list of children, and eventually also removed from memory (so make sure you are no longer referencing it anywhere).

```lua
onCreate = function(self)
    self.get.mySprite = self:createChild("Sprite", {
        texture = "mySpritesheet"
    })
end,

onUpdate = function(self)
    if Keyboard:justPressed(Key.Space) then
        if self.get.mySprite then -- check if 'mySprite' exists
            self.get.mySprite:destroy()
        end
    end
end
```

Alternatively if you want to deactivate a node (no showing and no updating) without fully destroying it you can call ```deactivate()``` and ```activate()``` instead.

## Retrieving Child Nodes of Child Nodes

Instead of retrieving child nodes in a daisy chain of nodes, use a node path instead.
```lua
-- Instead of this...
local getSprite = self.get.mySprite1.get.mySprite2.get.mySprite3.get.mySprite4.get.mySprite5

-- Do this:
local getSprite = self.get["mySprite1/mySprite2/mySprite3/mySprite4/mySprite5"]
-- Much more readable.
```

## Defining A Custom Node
Sometimes you may want to extend the functionality of a Node.
For this you use ```Nodes:define()```. Typically you'd do so in its own ```.lua``` file.

For example, if I made the file "*lua_scripts/custom_nodes/Player.lua*":
```lua
Nodes:define("Player", "Sprite", { -- Defining Player, extending from the Sprite node.
    -- Your definition table.
    texture = "myPlayerSpritesheet",

    onUpdate = function(self)
        -- Enter your player controls here.
    end
})
```

You have to then load this node into your game. You can do so from anywhere in your project, but I'd recommend doing it via your ```index.lua``` file.
```lua
Nodes:load("custom_nodes/Player")
 -- Searches for "custom_nodes/Player.lua" or "custom_nodes/Player.luac"
```

You can now use this custom node from anywhere in your project, e.g.

```lua
onCreate = function(self)
    self:createChild("Player", {
        x = -100,
        Y = 100
    })
end
```

You can also make custom nodes extending from your own custom nodes.

## Custom Functions

Often you will want to add custom functions to your nodes. You can do so by adding functions to the definition table!


You interact with your custom functions using the node member ```func```.

e.g. *In your World's onCreate()*
```lua
onCreate = function(self)
    self.get.mySprite = self:createChild("Sprite", {
        texture = "mySpriteTexture",

        fadeOut = function(self) -- Custom function to fade a sprite out using a tween.
            self.tween:to({ -- Tween to go from an alpha of 1 to 0 in one second.
                alpha = 0,
                duration = 1
            })
        end,
        
        fadeIn = function(self) -- Custom function to fade a sprite out using a tween.
            self.tween:to({ -- Tween to go from an alpha of 1 to 0 in one second.
                alpha = 1,
                duration = 1
            })
        end
    })

    self.get.mySprite.func.sayHello = function(self) -- Assign a new function outside of definition table.
        print(self.id)
    end
end
```

You would then access your custom function like this:
```lua
onUpdate = function(self)
    if Keyboard:justPressed(Key.Space) then
        self.get.mySprite.func:fadeOut() -- Access your custom function with node.func
    end
end
```

This works when you put custom functions in the definition tables of your custom nodes too!

[Click here for Tutorial [04] Loading Assets](https://github.com/BigBossErndog/Amara2/wiki/Tutorial-%5B04%5D-Loading-Assets)