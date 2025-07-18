# Loader

You access the loader from any node via ```self.load``` and call the relevant functions to load the type of asset you want. It is typical to do this from ```onPreload``` from any node.

Assets you load from one node is shared with all nodes within the same world.

The most common asset type you'll need to load into your game is an ```image```. E.g.

```lua
onPreload = function(self)
    self.load:image("myImage", "myImage.png") -- Will look for "assets/myImage.png"
end
```

Then you can use it for a ```Sprite``` or ```NineSlice``` node. E.g.
```lua
onCreate = function(self)
    self:createChild("Sprite", {
        texture = "myImage"
    })
end
```

You may also use a spritesheet to split your image up into frames. E.g.
```lua
onPreload = function(self)
    self.load:image("mySpritesheet", "mySpritesheet.png", 32, 32) -- Looks for "assets/mySpritesheet.png" and splits it into 32 x 32 pixel frames.
end
```
We will be getting familiar with more asset types and loading them as we explore more nodes in future tutorials.

# Creating a Loading Screen

Loading your assets will typically block the entire game until loading all assets has finished. This can cause a visible pause in your game.
Furthermore, loading assets will block ```onCreate``` from firing, so you can create your scene

You can set the Loader ```loadRate``` to define how many assets to load per frame. This can help prevent awkward pauses while loading and allow you to create animated sprites or text to indicate loading progress.

```lua
onPreload = function(self)
    self.load:font("myFont", "myFont.ttf", 10) -- Blocks the program while loading "myFont.ttf", pixel size 10.

    local loadText = self:createChild("Text", { -- Yes, you can still create child nodes from onPreload
        id = "loadProgressText",
        font = "myFont",
        text = "0%"
    })

    self.load:onLoadProgress(function(self, progress)
        -- onLoadProgress() fires every time an asset is loaded.
        -- Gives you the load progress in the range 0 to 1.
        loadText:setText(math.floor(progress * 100), "%") -- Set the text to 0% to 100% showing progress.
    end)

    self.load.loadRate = 5 
    -- Assets loaded from here will not block the game.
    -- The game will load 5 assets per frame, this can give you a smooth loading screen.

    self.load:tilemap("level1", "level1.tmx") -- loads "assets/level1.tmx", a tilemap made with Tiled.
    self.load:spritesheet("playerSprite", "playerSprite.png")
    -- etc, keep loading from here.

    self.load:whenDone(function(self) -- Fires when loading is complete.
        self:getChild("loadProgressText"):destroy() -- Clean up, remove loading text
    end)
end,

onCreate = function(self)
    -- onCreate() only fires once all assets have finished loading.
    
    self:createChild("Tilemap", {
        tilemap = "level1"
    })

    self:createChild("Sprite", {
        texture = "playerSprite"
    })
end

```

Now you can now disguise the loading of assets behind a nice-looking loading screen!

[Click here for Tutorial [05] Scenes and Cameras](https://github.com/BigBossErndog/Amara2/wiki/Tutorial-%5B05%5D-Scenes-and-Cameras)