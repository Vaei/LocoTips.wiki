# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

# Intro

> [!IMPORTANT]
> Make informed decisions with your blending
> <br>Understand why Inertialization exists
> <br>And learn how to use Dead Blending effectively

> [!TIP]
> [Bonus Reading](https://theorangeduck.com/page/propagating-velocities-through-animation-systems) from Epic's animation programmer responsible for Dead Blending - Daniel Holden

# Cheat Sheet

* `Standard Blend` is expensive but predictable: Use for predictable and stable results
* `Dead Blending` is cheap with great results but imprecise: Use for blending locomotion
* `Inertialization` is cheap with variable results but precise: Switch to this instead of Dead Blending when attacking, etc.

# The briefest history

_a.k.a "What is Inertialization?"_

Blending two animation poses together means evaluating two animation poses which means twice the cost. Sometimes you're blending more than two.

Gears of War wanted to avoid this performance cost. Their answer was blending bone velocities instead of animation poses. When blending begins the old animation pose is no longer evaluated, thus there is only ever one pose being evaluated at a time. It worked pretty well.

# Inertialization

Inertialization is one of the best things to hit Unreal's Anim Graph.

Being able to drop the previous state means we can have rapid re-entry into states with complex initialization/caching without worrying about the _previous_ state expecting historic properties. Its a game-changer.

To use it, switch the blend mode from `Standard Blend` to `Inertialization`.

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/f992019b-c972-4b0c-b2de-325cd5512c0f" />

Then add an `Inertialization` node after everything utilizing inertialization.

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/d9e208f8-56d5-483b-871a-d638107762e0" />

That's it.

> [!TIP]
> You will find inertialization in many places, including montages, pose blend nodes, etc.
> <br>Just make sure they all appear in the chain prior to your inertialization node!

> [!WARNING]
> Inertialization blends very poorly in certain cases
> <br>Over-using it for locomotion animations such as blending to and from your run cycle will result in the legs flailing around wildly when extreme pose shifts occur

# Dead Blending

Dead Blending was intended as a drop-in replacement for inertialization and was added in 5.3. Using it is exactly the same as using inertialization, except you swap the Inertialization node for Dead Blending.

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/f0a6a85d-e44f-4fea-85cc-6b9fff91faad" />

> [!WARNING]
> Dead Blending can blend imprecisely, so your melee attacks may end up aiming in the wrong direction entirely when blending in certain ways (e.g. upwards instead of ahead when you started moving moments before started attacking)

# The solution

_a.k.a the compromise_

You don't have to choose between `Standard Blend`, `Inertialization`, or `Dead Blending` as a whole. You use the best option for the specific use-case.

Use Standard Blend when you want predictable and safe results. Otherwise, use Dead Blending. Unless you are doing something with the arms that require precision such as swinging a sword, then use Inertialization.

It looks like this:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/0d47e4c7-bd19-4da7-a2c0-b7f9ca37ec9a" />

> [!TIP]
> The `Blend Poses by bool` node uses `Standard Blend`

For example:

```cpp
bUseInertialization = (bIsAttacking || bIsMantling || bIsVaulting) && OwnerComponent->IsPlayingNetworkedRootMotionMontage()
```

# Know this

## Improving Inertialization Results

Consider enabling the CVar by default `a.AnimNode.Inertialization.IgnoreDeficit`

You may get better results this way. But you should do your own testing.

Add to your `DefaultEngine.ini`:

```ini
[SystemSettings]
a.AnimNode.Inertialization.IgnoreDeficit=1
```

## Filtered Curves

There are plenty of settings on the Inertialization and Dead Blending nodes, but the most important by far is `FilteredCurves`. This allows you to remove the blending from any animation curves.

This is used by my [Actor Turn In Place](https://github.com/Vaei/TurnInPlace) plugin to prevent blending values affecting the curves. It's also used for metacurves that contain extracted data such as a specific time value which I do not want to change due to blending. Sometimes you want these values to blend, but if you don't, add them to the array.