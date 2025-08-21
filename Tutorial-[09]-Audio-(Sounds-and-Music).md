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
        audio = "myAudioAsset",
        -- By default the node will take the ID of the asset "myAudioAsset." 
        -- Give it an ID to access it via a different key, e.g. self.audio:getChild("myAudio")
        id = "myAudio",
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

## AudioGroup

You can group up your audio, for example if you wanted to split up music and sound effects.

AudioMaster itself is a type of AudioGroup. All you new audio must be created as children for the group you intend them to be a part of.

For example:

```lua
onCreate = function(self)
    local musicGroup = self.audio:createChild("AudioGroup", {
        id = "music" -- Make sure to set a key for easy access.
    })

    musicGroup:createChild("Audio", { -- Add audio to your newly created group.
        audio = "myMusic"
    })

    local sfxGroup = self.audio:createChild("AudioGroup", {
        id = "sfx"
    })

    sfxGroup:createChild("Audio", {
        audio = "jumpSFX"
    })

    -- To play a sound you must refer to the entire path to the sound.
    -- e.g.
    self.audio:play("sfx/jumpSFX")
end
```

You can also add AudioGroups within AudioGroups, in case you'd like to make use of that.

Here is various stuff you can do with AudioGroups:

```lua
Local group = self:createChild("AudioGroup", {
    id = "myGroup"
})

group:stop() -- stops any playing audio within the group.

group:pause() -- Pause all sounds within the group.

group:resume() -- Resume paused when the group is paused.

group:play("id") -- Play sound within the group with given ID.

group:stop("id") -- Stop sound within the group with given ID.

group.volume = 0.5 -- Sets volume of group to 50%, stacks on top of the volumes of individual sounds.
```

