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

    myText.text = "This is awesome!" -- Change the text shown.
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

## Text Progress

You can access and set the ```progress``` property to determine how many characters are showing. 

This doesn't affect word wrap, so it is a clean way to handle text showing character by character for dialogue boxes.

```lua
myText.progress = 3

myText:progressText(4) -- show 4 more characters.
```

There is also an ```AutoProgress``` Action which you can use to handle text progression.

```lua
myText:autoProgress(10) -- auto progress at a rate of 10 characters per second.

-- Or pass a table for more options.
myText:autoProgress({
    speed = 10 -- progress at a rate of 10 characters per second.
    start = 2 -- start from the 2nd character.
    progressUntil = 18 -- Progress and stop at the 18th character.
    skipCondition = function(myTextNode, selfProgressAction)
        -- If space is pressed while progressing, skip to the end.
        if Keyboard:justPressed(Key.Space) then
            return true
        end
        return false
    end
})
```

## Text Manipulation

