## Keyboard

Keyboard controls are a vital form of control for your PC players.
Here are some examples of Keyboard usage:

```lua
if Keyboard:isDown(Key.Right) then
-- Keyboard:isDown is true for the entire duration is key is pressed.
    player.func:moveRight()
end

if Keyboard:justPressed(Key.Space) then
-- Keyboard:justPressed is true only for the exact moment a key is pressed.
    player.func:jump()
end

if Keyboard:justReleased(Key.Z) then
-- Keyboard:justReleased is true only for the exact moment a key is released.
    player.func:attack()
end

if Keyboard:timeHeld(Key.X) > 3 then
    -- Keyboard:timeHeld gets you the amount of time a key is held.
    player.func:specialAttack()
end

if Keyboard:justReleased(Key.Left) and Keyboard:timeHeld(Key.Left) < 0.5 then
    -- This is how to check if the key is just tapped, not held down.
    player.func:dodgeLeft()
end
```

## Gamepads

Gamepads are a common way players choose to play their games on PC, and mandatory if you're targeting console or Steam Deck.
Here some examples of how you can use Gamepads:
```lua
if Gamepads:isDown(Button.Up) then
    -- This checks any gamepad for the up button.
    player.func:moveUp()
end

if Gamepads:getGamepad(2).active then -- Check if the second controller is connected.
    if Gamepads.getGamepad(2):justPressed(Button.A) then
        player2.func:attack()
    end
end

Gamepads.onGamepadConnected = function(gamepad) -- Callback is fired when a gamepad is connected.
    self.get.players[gamepad.index] = self:createChild("Player")
end

Gamepads.onGamepadDisconnected = function(gamepad) -- Callback is fired when a gamepad is disconnected.
    if self.get.players[gamepad.index] then
        self.get.players[gamepad.index]:destroy()
        self.get.players[gamepad.index] = nil
    end
end

```

## Control Schemes

Sometimes you want to bind several inputs under a single control. Or maybe you just want an easy way to bind Keyboard and Gamepads to a single control.
For this you can use Control Schemes!

```lua
local leftControl = Controls:scheme("left")
leftControl:setKeys(Key.Left, Key.A) -- Sets the left control to Left Arrow key and A.
leftControl:addKeys(Key.J) -- Appends the J key to left control.

leftControl:setButtons(Button.DpadLeft) -- Adds the left dpad button on a gamepad to left control.

if Controls:isDown("left") then -- Using the control scheme.
    self:move(-10 * deltaTime, 0)
end
```
[Click here for Tutorial [11] Node Input (clicking and hovering)](https://github.com/BigBossErndog/Amara2/wiki/Tutorial-%5B11%5D-Node-Input-(clicking-and-hovering))