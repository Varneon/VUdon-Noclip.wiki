## `Noclip Trigger Method`

_Method for triggering the noclip mode_

How should noclip be triggered.
* [NoclipTriggerMethod](https://github.com/Varneon/VUdon-Noclip/blob/c42aa95ce70faf37ad833fdffb9695fb45163ddf/Packages/com.varneon.vudon.noclip/Runtime/Udon%20Programs/NoclipEnums.cs#L6).DoubleJump - Any time the player executes a double jump within the duration of `Toggle Threshold`, the noclip will be toggled on or off.
* [NoclipTriggerMethod](https://github.com/Varneon/VUdon-Noclip/blob/c42aa95ce70faf37ad833fdffb9695fb45163ddf/Packages/com.varneon.vudon.noclip/Runtime/Udon%20Programs/NoclipEnums.cs#L6).APIOnly - Noclip can only be triggered via public methods, `_EnableNoclip()`, `_DisableNoclip()` or `_SetNoclipEnabled(bool)`

## `Toggle Threshold`

_Time in which jump has to be double tapped in order to toggle noclip_

How many seconds the player has time to execute double jump in order to toggle the noclip on or off

## `Speed`

_Maximum speed in m/s_

## `VR Input Multiplier`

_Input speed multiplier curve for VR._

VR player's movement input will be multiplied by the curve's Y (vertical) axis at the magnitude of specified point on the X (horizontal) axis.

* Horizontal (0-1): VR movement input magnitude
* Vertical (0-1): Speed multiplier

## `Desktop Speed Fraction`

_Speed multiplier when Shift is not pressed_

When a desktop player is not holding Shift (sprint), the movement input will be multiplied by this value

## `Desktop Vertical Input`

_Allow vertical movement on desktop_

Should desktop players be able to move on the world's Y (vertical) axis by pressing keys on their keyboard defined below

## `Up Key`

_Key for ascending on desktop_

## `Down Key`

_Key for descending on desktop_