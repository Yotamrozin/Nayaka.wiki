To create the motion textures, we have to start from the motion's primary element - the single key press.
> things that come together create something new, that operates differently and cannot be reduced to its parts - that's magic.

# What happens when a key is pressed?
## The single press
When a key is pressed, it adds force. 
> Force can mean very different things to different bodies.
Force has _attack_ and _release_ (or decay)
### Release
Force has a decay, or release time. And this decay can be interpolated through different functions (different sinus shapes).
### Attack
Force has an attack time - Once a key is pressed it can spike from 0 to 0.5 immediately, or it can use the duration of the press to rise smoothly. The smooth function can differ from body to body.

## Accumulation of key presses
Accumulation happens only when a key is willing to accept more. It can also reject it.
The options for the accumulation of forces are the following:
1) _Additive / Subtractive_- when a key is willing to accept more, the key press will add another force unit (over time. It includes its attack and release times). When it is rejecting, it will subtract.
2) _Exponential_ - The (concurrent) power of a key press multiplies the next desired one.