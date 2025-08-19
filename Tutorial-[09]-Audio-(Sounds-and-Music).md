## Audio

Every good game requires sound! Whether it be music or sound effects!
Amara2 supports wav, ogg and mp3 file types.

Load your audio in as so:

```lua
onPreload = function(self)
    self.load.audio("myAudio", "sounds/myAudio.wav") -- loads file from "assets/sounds/myAudio.wav"
end
```
