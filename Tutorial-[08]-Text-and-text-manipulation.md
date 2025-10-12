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

    -- Or just use a string, supports basic colors.
    myText.color = "red"

    -- Using the Colors enum is still the most performant way though.
    myText.color = Colors.Blue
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
        if Keyboard:justPressed(Key.Space) then
            -- If space is pressed while progressing, skip to the end.
            return true
        end
        return false
    end
})
```

## Text Manipulation

You can manipulate text in various ways. 
You directly enter tags within the string of text:

```lua
myText.text = "This is ${red}Red${end}" -- The 'Red' part will be colored red.
```
Every tag takes the format ```${key}```. The key can be a color, or you can use a lua table!

For example:
```lua
myText.text = "Oooohhh I'm a ${alpha = 0.5}ghoooosssttt${end}" -- ghoooosssttt will be translucent.
```

You can also use a text manipulator for greater control!

Text manipulators are functions which act on each character of a Text.

```lua
-- Sets to the key 'hint'
myText:setManipulator("hint", function(index, time, character)
    -- 'index' gives the index of the character.
    -- 'time' gives the current lifetime of the Text.
    -- 'character' gives the character itself, e.g. 'A'

    -- return a table detailing what to do with the character.
    return {
        color = Colors.Yellow,
        offsetY = math.random() * 2 - 1 -- Float number between -1 and 1,
        offsetY = math.random() * 2 - 1 -- Float number between -1 and 1,
        alpha = (math.sin(time * 10) + 1) / 2 -- Fades from 0 to 1, and back again repeatedly.
    }
end)
```

This manipulator will cause the text to become yellow and shake around, and fade in and out.

You can then you can use it like so:

```lua
myText.text = "This is an obvious ${hint}HINT${end}!" -- targets the word 'HINT' only.

-- Or you can do this to set the manipulator for the entire text.
myText.manipulator = "hint"
```


[Click here for Tutorial [09] (Sounds and Music)](https://github.com/BigBossErndog/Amara2/wiki/Tutorial-%5B09%5D-Audio-(Sounds-and-Music))