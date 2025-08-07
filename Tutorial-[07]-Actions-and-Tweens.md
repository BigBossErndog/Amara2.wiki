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

- ```onPrepare``` fires at the start of the Action, soon after it is created.
- ```onAct``` repeats every frame until the action is completed.
- ```onComplete``` fires after the Action is complete.

Here is an example of an Action that moves a Node from the left of the screen to the right:

```lua
Nodes:define("Left2Right", "Action", {
    onPrepare = function(actor, self)
        -- unlike other nodes, the first argument refers to the 'actor' the Action is tied to.
        -- The second argument refers to the Action itself.

        actor.x = actor.world.left -- Go to the left of the world
    end,

    onAct = function(actor, self, deltaTime)
        actor.x = 10 * deltaTime -- Moves right by 10 pixels a second.

        if actor.x >= actor.world.right then
            -- Complete once it reaches the right.
            self:complete()
        end
    end,

    onComplete = function(actor, self)
        -- Fade out once it reaches the right side.
        actor.tween:to({
            alpha = 0,
            duration = 0.5
        })
    end
})
```

## Tweens