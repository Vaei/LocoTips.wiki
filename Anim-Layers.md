# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

> [!IMPORTANT]
> Animation Layers are not suited to weapon switching

> [!NOTE]
> Lyra has different Anim Layers for each weapon. There is a Rifle layer and a Pistol layer, etc.
> <br>This shows their intent - that Anim Layers are suited to weapon switching

_Credit to Cedric 'eXi' Neukirchen for digging into this bug and sharing his findings - You can [read his detailed post here](https://forums.unrealengine.com/t/excessive-anim-init-time-very-large-iteration-of-cached-pose-hierarchies/2616569/5?u=salty_panda_st)_

> [!WARNING]
> There are some caveats with this
> <br>Read "The Bug" below or refer to Cedric's post and contemplate the information presented here to decide if you need to give up your existing Anim Layers

# The Problem

If you are developing on a powerful computer, then you may not have noticed the considerable frame hitch when you switch weapons and therefore layers.

When we build a locomotion system The-Right-Way :tm: we build it to execute as much logic as possible on worker threads to free up the game thread. The game thread exists only to cache properties for use in worker threads. Our animation poses update from worker threads also. However this heavy layer initialization occurs on the game thread.

It doesn't need to be this way. Epic can fix this if they want to. They can even make it link layers on worker threads like Cedric did for his project. But they're now focused on AnimNext and it is unlikely to be solved.

# The Solution

> [!IMPORTANT]
> These problems with Anim Layers do not matter
> <br>Anim layers are not necessary or even desirable in this context, there is a **better** way:
> <br>[Anim Data Assets](https://github.com/Vaei/LocoTips/wiki/Anim-Data-Assets)

Anim Data Assets are better suited to this task regardless of this bug. They are not merely a workaround for the bug.

# Control Rig

> [!CAUTION]
> Control Rig runs on a virtual machine (VM)
> <br>This VM has a high initialization cost and it initializes every time you switch layers!
> <br>Doubly whammy for the frame cost

# The Bug

When we initialize the Main Anim Graph (MAG) it wants to increment it's `InitializationCounter`. 

When a Linked Sub Graph initializes, it synchronizes it's initialization counter with the MAG instead of incrementing the MAG's counter.

This means that if it synchronizes the counter, but the MAG still has an invalid initialization counter, then it will never get a valid initialization counter.

This occurs in particular with replication when we're not instantly ticking animations when the Mesh inits, but deferring to the worker threads instead, by setting `bTickAnimationOnSkeletalMeshInit` to `false`.

As a result of this, any `SaveCachedPose` node you have will spam it's initialization attempt until this statement returns `true`:

```cpp
if (!InitializationCounter.IsSynchronized_Counter(Context.AnimInstanceProxy->GetInitializationCounter())
```

This isn't producing the expected result because the counter was synchronized to an invalid counter. It does eventually resolve itself. This is what causes the frame hitches.