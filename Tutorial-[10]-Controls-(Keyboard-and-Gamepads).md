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
```