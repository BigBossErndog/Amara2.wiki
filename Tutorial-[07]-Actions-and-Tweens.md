## Actions

Actions are Nodes used for repeatable behaviors. You've already been exposed to one: ```Animation```.

For example:
```lua
mySprite:animate("waveHello")
```
This is just short form for:
```lua
mySprite:createChild("Animation", {
    Key = "waveHello"
})
```
## Tweens