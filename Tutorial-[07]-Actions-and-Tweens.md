## Actions

Actions are Nodes used for repeatable behaviors. You've already been exposed to one: ```Animation```.

For example:
```lua
mySprite:animate("waveHello")
```
This is just short form for:
```lua
mySprite:createChild("Animation", {
    key = "waveHello"
})
```

You can create your own Actions to make repeatable behaviors.

For Actions you use the functions ```onPrepare```, ```onAct``` and ```onComplete```.

## Tweens