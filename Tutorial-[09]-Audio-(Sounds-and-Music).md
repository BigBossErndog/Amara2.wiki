## Audio

Every good game requires sound! Whether it be music or sound effects!
Amara2 supports wav, ogg and mp3 file types.

First thing to be aware of is the AudioMaster node, it created automatically as a child of the World.
You can access it via any node:
```lua
node.audio
self.audio -- common argument from functions.
```

Setting the volume of the AudioMaster will set the volume of all your audio.
```lua
self.audio.volume = 0.5 -- half volume in a range of 0 to 1, default 1
```

You will be adding all your audio related nodes as children of the AudioMaster.


Load your audio in as so:

```lua
onPreload = function(self)
    self.load.audio("myAudio", "sounds/myAudio.wav") -- loads file from "assets/sounds/myAudio.wav"
end
```
Then add it to the AudioMaster as a child:

```lua
onCreate = function(self)
    Local myAudio = self.audio:createChild("Audio", {
        id = "myAudio", -- Give it an ID to easily access it via self.audio:getChild("myAudio")
        audio = "myAudio",
        volume = 0.8 -- 0 to 1, default 1
        loop = true -- If you'd like to loop it.
    })
end
```

Here are the various functions for what you can do with the audio:

```lua
myAudio:play() -- Play sound.
-- or
self.audio:play("myAudio") -- play from the AudioMaster.

myAudio:stop() -- Stop sound.
-- or
self.audio:stop("myAudio") -- stop from the AudioMaster.

-- Fade out the audio.
myAudio.tween:to({
    volume = 0,
    duration = 2
})

```


