## Creating Child Nodes
Every ```Node``` in your game is to be created as a child of your ```World``` node, in a big World Tree of nodes being children of other nodes.

For example in your World's ```onCreate``` function you'd create a sprite like this:

```lua
onCreate = function(self)
    local mySprite = self:createChild("Sprite", {
        Id = "MySprite"
        texture = "mySpritesheet"
    })
end
```

You could then create child nodes of your Sprite. For example, adding sprites to another sprite will attach them to the base sprite and they will all move around and rotate together.

```lua
onCreate = function(self)
    local mySprite1 = self:createChild("Sprite, {
        id = "MySprite1",
        texture = "mySpritesheet",

        sayHello = function(self)
            print("Hello from " .. self.id .. "!")
        end
    })

    local mySprite2 = mySprite1:createChild("Sprite", {
        id = "MySprite2",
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

You may need to grab your children. You can do so by setting an ```id``` for your nodes, as I have above.
Then you use the ```children``` property, which is a table array containing all of a node's child nodes.

```lua
onUpdate = function(self)
    if Keyboard:justPressed(Key.Space) then
        local sprite1 = self.children["MySprite1"]
        sprite1.func:sayHello() -- Prints "Hello from MySprite1!"
        
        -- Getting the child of a child.
        local sprite2 = self.children["MySprite1/MySprite2"]
        sprite2.func:sayBye() -- Prints "Bye from MySprite2!"
        
        -- Get a child by index.
        sprite1 = self.children[1] -- First child, index starts at 1
    end
end
```

## Destroying a Node
You can destroy a ```Node``` to obliterate it (and also its children) from existence. It will be removed automatically from its parent's list of children, and eventually also removed from memory (so make sure you are no longer referencing it anywhere).

```lua
onCreate = function(self)
    self:createChild("Sprite", {
        id = "mySprite",
        texture = "mySpritesheet"
    })
end,

onUpdate = function(self)
    if Keyboard:justPressed(Key.Space) then
        local mySprite = self:getChild("mySprite")
        if mySprite then -- check if 'mySprite' exists
            mySprite:destroy()
        end
    end
end
```

Alternatively if you want to deactivate a node (no showing and no updating) without fully destroying it you can call ```deactivate()``` and ```activate()``` instead.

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

e.g. *In your World's onCreate()*
```lua
onCreate = function(self)
    self:createChild("Sprite", {
        id = "fadingSprite",
        texture = "mySpriteTexture",
        
        fadeOut = function(self) -- Custom function to fade a sprite out using a tween.
            self.tween:to({ -- Tween to go from an alpha of 1 to 0 in one second.
                alpha = 0,
                duration = 1
            })
        end
    })
end
```

You would then access your custom function like this:
```lua
onUpdate = function(self)
    if Keyboard:justPressed(Key.Space) then
        local sprite = self.children["fadingSprite"]
        sprite.func:fadeOut() -- Access your custom function with node.func
    end
end
```

This works when you put custom functions in the definition tables of your custom nodes too!

## Props
Every node has ```props``` property which is an empty table which you can do with as you please.

Use this to store various data about your nodes!

e.g. *Inside a custom Player node.
```lua
onCreate = function(self)
    self.props.health = 100 -- Use 'props' to store info like health.
end
```
You can also store nodes in your props, which is another way to easily access nodes you create.
```lua
onCreate = function(self)
    self.props.player = self:createChild("Sprite", {
        texture = "myPlayerTexture",

        jump = function(self)
            -- Insert jump logic here.
        end
    })
end,
onUpdate = function(self)
    local player = self.props.player
    if Keyboard:justPressed(Key.Space) then
        player.func:jump()
    end
end
```

[Click here for Tutorial [04] Loading Assets](https://github.com/BigBossErndog/Amara2/wiki/Tutorial-%5B04%5D-Loading-Assets)