## Audio

Every good game requires sound! Whether it be music or sound effects!
Amara2 supports wav, ogg and mp3 file types.

First thing to be aware of is the AudioMaster node, it created automatically as a child of the World.
You can access it via any node:
```lua
-- Get the AudioMaster.
node.audio
self.audio -- common self argument from functions.
```

Setting the volume of the AudioMaster will set the volume of all your audio.
```lua
self.audio.volume = 0.5 -- half volume in a range of 0 to 1, default 1

-- Use master volume to control overall volume (like a user setting), then use volume for fading in and out.
self.audio.masterVolume = 1 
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
    local myAudio = self.audio:createChild("Audio", {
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
        masterVolume = 0.8 -- Using masterVolume for user setting.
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
local group = self:createChild("AudioGroup", {
    id = "myGroup"
})

group:stop() -- stops any playing audio within the group.

group:pause() -- Pause all sounds within the group.

group:resume() -- Resume paused when the group is paused.

group:play("id") -- Play sound within the group with given ID.

group:stop("id") -- Stop sound within the group with given ID.

group.volume = 0.5 -- Sets volume of group to 50%, stacks on top of the volumes of individual sounds.
```

## AudioPool

Audio are single channel, they can only play once at a time. The sound must finish before you can play it again. If you have a sound that plays repeatedly that may overlap then you can use an AudioPool.

```lua
onCreate = function(self)
    local audioPool = self.audio:createChild("AudioPool", {
        audio = "mySoundEffect",
        poolSize = 8 -- 8 layers of this sound can play at once.
    })

    audioPool:play()

    self.audio:play("mySoundEffect") -- Will play the AudioPool.
end
```

Another use of AudioPools is if you'd like a different sound to play each time. You can add multiple different sounds to an AudioPool, and you can choose to play the sounds in sequential order or random order.

```lua
onCreate = function(self)
    local audioPool = self.audio:createChild("AudioPool", {
        id = "randomSound",
        audio = { "sfx1", "sfx2", "sfx3" },
        randomOrder = true -- Use this for random order, otherwise sequential in order they are listed.
    })

    audioPool:play() -- Play random sound.
    
    self.audio:play("randomSound") -- Play random sound.
end
```

[Click here for Tutorial [10] Controls (Keyboards and Gamepads)](https://github.com/BigBossErndog/Amara2/wiki/Tutorial-%5B10%5D-Controls-(Keyboard-and-Gamepads))