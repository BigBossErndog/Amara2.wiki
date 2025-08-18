## Text

Most likely you will want to use Text to communicate with your player. Amara2 supports the ```.ttf``` font file format.

Load your fonts like this:

```lua
onPreload = function(self)
    self.load:font("myFont", "fonts/myFont.ttf", 10) -- Looks for font at "assets/font/myFont.tff", at size 10.
end
```

Note: Fonts must be loaded in at a specific size. You must load the font again if you require a different size.

You then create a new ```Text``` using that font:

```lua
onCreate = function(self)
    local myText = self:createChild("Text", {
        font = "myFont",
        text = "Hello World!"
    })
end
```

By default, Texts are rendered white. You may then change the color of the Text as you will.

```lua
onCreate = function(self)
    local myText = self:createChild("Text", {
        font = "myFont",
        text = "Hello World!",
        color = Colors.Black -- Set color to black
    })
    
    -- Use a hex color string to have fine control over the color.
    myText.color = "#00ff00" -- green
end
```

## Text Manipulation
