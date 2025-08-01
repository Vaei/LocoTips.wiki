# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

> [!CAUTION]
> Unreal Engine does not have a Notify System that is guaranteed to trigger

# Preface

This must be surprising to hear. Surely you have built robust systems with notifies for reloading, changing movement modes, and many other gameplay critical systems.

And surely you have heard the age-old adage "Animation should not drive gameplay" to some effect.

A lot of modern developers now decry this adage because of notifies. They think it is OK to have montages drive gameplay. They think it is the exception.

It is not.

## Its Lying in Wait

You have nearly finished your game. You have filled your world(s). And now either yourself, your testers, or your players have started complaining about bugs.

Maybe you got stuck in `MOVE_Flying` movement mode after a montage despite your notify state putting you back in `MOVE_Falling`. Or your Evade's invulnerability frames sometimes don't work. Or your reload never provided the ammo.

# The Problem

There are two types of notifies. `Queued` notifies and `Branching Point` notifies.

Queued notifies can be dumped if there is too much going on. This happens reasonably often and a lot of people already know this.

`Branching Point` notifies technically are guaranteed to trigger. Except... only 1 branching point notify per frame will trigger.

When you have a finished game with complex combat, can you be certain you will never have 2 critical notifies fire on the same frame?

You cannot. It caught us on Legacy: Steel & Sorcery.

# The Solution

Remember the adage? Don't let your animation drive your gameplay.

The triggering of an animation montage stems from gameplay. When you trigger the montage the simplest solution to this is to start a timer to do what your notify previously did.

This is an extremely simple implementation, but its reliable.

A better implementation is to parse the montage for any notifies of a specific type, and then call their trigger functions based on a timer.

However, there are many considerations to be handled here - what if the montage ends, or some other state should invalidate this "notify". Or we change montage sections.

I created Play Montage nodes that gather these notifies and manages the timers alongside the notifies, with support for notify states. It also has further functionality such as optionally guaranteeing a notify will trigger even if you offset the start time beyond where the notify lies, and optionally ensuring notifies trigger even if the montage ends before it reaches them.

You can get [PlayMontagePro](https://github.com/Vaei/PlayMontagePro) here for free.