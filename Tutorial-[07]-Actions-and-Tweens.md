## Actions

Actions are Nodes used for repeatable behaviors. You've already been exposed to one: ```Animation```.

For example:
```lua
mySprite:animate("waveHello")
-- or
mySprite.animation = "waveHello"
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
        -- unlike other functions, the first argument of Action functions refers to the 'actor' the Action is tied to.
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

You can then use this new Action as so:

```lua
onCreate = function(self)
    local myRectangle = self:createChild("FillRect", {
        width = 32,
        height = 32,
        color = Colors.Blue
    })
    
    myRectangle:createChild("Left2Right", {
        -- Overriding the onComplete function.
        onComplete = function(self)
            -- Now it will spin 360 degrees instead of fading out.
            self.tween:to({
                rotation = self.rotation + math.rad(360) -- Convert to radians first.,
                duration = 0.5
                ease = Ease.SineInOut 
            })
        end
    })

    -- Or you can just used as is:
    myRectangle:createChild("Left2Right")
end
```

## Tweens
Tweens are Actions which transition a Node property from one value to another.

For example, here is a tween making a sprite go from the left of the screen to the right of the screen.

```lua
sprite.x = self.world.left -- Put the sprite at the left of the screen

-- In the span of 1 second, move the sprite from the left to the right of the screen.
sprite.tween:to({
    x = self.world.right,
    duration = 1
})
```

### Ease
Ease dictates the rate a tween will transition a property over time.
You can refer to this website for all the different kinds of eases (all of them are supported in-engine): https://easings.net/

For example, using ```Ease.SineInOut``` will make a tween accelerate at the start and decelerate towards the end, resulting in a very smooth movement.

```lua
sprite.x = self.world.left

sprite.tween:to({
    x = self.world.right,
    duration = 1,
    ease = Ease.SineInOut
})
-- very smooth!
```

You tween almost everything, such as the ```width``` or ```height``` of FillRect, or even the ```backgroundColor``` of the bworld!

```lua
if Keyboard:justPressed(Key.Space) then
    -- This tweens the background from red to green.
    self.world.tween:to({
        backgroundColor = Colors.Red,
        duration = 2.5
    }):to({ -- You can even chain tweens like this!
        backgroundColor = "#00ff00" -- Use a hex string for fine control over the color.
        duration = 1
    })
end
```

Tweens are convenient because you can put functions like ```onComplete``` and ```onProgress``` in the tween table.

```lua
onCreate = function(self)
    local mySprite = self:createChild("Sprite",
        texture = "mySpritesheet"
    })
    
    mySprite.tween:to({
        tint = Colors.Red, -- Slowly make the sprite tinted red.
        duration = 1,
        
        onProgress = function(actor, self, progress, deltaTime)
            -- onProgress fires every frame.
            -- The third argument 'progress' is a number from 0 to 1.
            
            print(actor.color) -- Lets just print to see what color the sprite is at.
        end,

        onComplete = function(actor, self)
            actor:destroy() -- Become red and die!
        end
    })
end
```

Experiment with tweening many different Node properties! (Also report if any are causing crashes :D)

You actually don't have to just tween nodes either, you can tween any lua table! As long as the one handling the tween is a node.

```lua
onCreate = function(self)
    local data = {
        number = 0
    }
    
    -- Count to 10 in 10 seconds.
    self.tween:to({
        target = data, -- Set the target lua table or node.
        number = 10,
        duration = 10,
        onProgress = function() -- Calls every time the tween progresses.
            print(data.number)
        end
    })
end
```


[Click here for Tutorial [08] Text and text manipulation](https://github.com/BigBossErndog/Amara2/wiki/Tutorial-%5B08%5D-Text-and-text-manipulation)
