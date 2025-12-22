# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

> [!IMPORTANT]
> Animation performance is absolutely critical for games with large character counts
> <br>Building it the right way from the beginning will save you a lot of work later
> <br>This page will provide both the explanation as well as the structure to use to achieve the best performance

# Technical Details

If you want to skip to the implementation - [Click here](https://github.com/Vaei/LocoTips/wiki/Structuring%3A-Fast-Path%2C-Worker-Threads%2C-Performance#implementation)

## Worker Threads

Worker Threads update asynchronously away from the Game Thread. This means that they are the best bang for buck in terms of performance.

## Fast Path

Fast Path means that there is no BP VM overhead because we're not calculating anything in BP.

The way Fast Path is presented to the developer is abysmal. Do you see this lightning icon?

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/ae8a525e-b3c2-4612-8387-3afc4277309a" />

The lightning icon means it uses Fast Path. However take note of the Layered blend per bone node to the left. It has no lightning node. But it will still use Fast Path, because the only time an animation node will _not_ use Fast Path is if it has a property that is updated from Blueprint.

As such, Epic decided it would be redundant to have that icon appear if a node can only ever use Fast Path, instead of adding the icon to any node that uses Fast Path. Confused? You should be. Epic's decision was incorrect.

### Warn About Blueprint Usage

There is no need to rely on the icon to determine if you are using the Fast Path.

If you select `Class Settings` you can enable `bWarnAboutBlueprintUsage`. Now if you lose Fast Path, you will get a compiler warning both in the Compiler Results and on the specific Anim Graph Node.

Enabling this option is always the first thing I do.

### Forfeiting Fast Path

Sometimes you might not mind losing Fast Path and updating in the BP VM. If you have complex logic that rarely runs, you might be willing to sacrifice Fast Path in those rare moments to simplify your work.

Historically animation updated on the game thread so Fast Path was very important. Because it now updates mostly on worker threads if you follow this implementation, it likely has far less consequence. However dedicated servers often have poor threading and tend to update animation on the game thread, so if you have a reason that your dedicated server needs an accurate representation of the character and is updating animation, this is likely where you will pay this cost.

## Accessing Threaded Properties

### C++

There is no C++ equivalent of the `Property Access` node but it would be entirely redundant.

If you need to access a property on the Main Anim Graph from a Sub Anim Graph such as a Linked Layer - You can read how to do this in [Access the Main Instance](https://github.com/Vaei/LocoTips/wiki/Accessing-the-Main-Instance)

### Blueprint

We use Property Access to retrieve properties that were cached from the game thread when updating in worker threads - these functions are designated as `ThreadSafe[Update/etc.]`

Property Access is very fast.

Press Tab or RMB and type `pr acc` in the context menu to retrieve a `Property Access` node

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/3a06d61c-f5e6-4226-9721-9b84505bbf8d" />

Use the drop-down arrow to select the property you wish to access

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/f6a28666-7bb9-42a9-8831-85df30be3e53" />

## Blueprint or C++

Locomotion systems might appear to be a visual task and suited to blueprint development after you've spent some time working in the anim graphs, but it needs to be said:

> [!CAUTION]
> Locomotion Systems cannot be built well in Blueprint and require C++

> [!TIP]
> You can of course build your single player hobby project with 5 characters fully in BP, and when you are learning you should do exactly this for the iteration times

For an actual production game, running your animation in a virtual machine is _extremely_ expensive. Blueprint runs in a virtual machine. This cost adds up when it spans multiple characters and you require budget for other things.

Blueprint also has extremely limited capability to add editor tooling. Manually setting up each animation by hand can be a tedious task, even for the most simple of systems, and prone to user error.

## Async Initialization

By default animation initialization runs on the game thread, despite the option being added in 4.19 the default never changed.

Open your project settings and disable `bTickAnimationOnSkeletalMeshInit`

Alternatively add it directly to your `DefaultEngine.ini`

```ini
[/Script/Engine.AnimationSettings]
bTickAnimationOnSkeletalMeshInit=False
```

> [!WARNING]
> This may have side effects - Test thoroughly if its an existing system

> [!CAUTION]
> There is a known bug associated with this and [Anim Layers](https://github.com/Vaei/LocoTips/wiki/Anim-Layers)

## Control Rig

Control Rig is totally acceptable to use, but with consideration:

Control Rig also runs in a virtual machine called RigVM. It is fast on update but very slow on initialize. It will initialize when you change Anim Layers.

> [!TIP]
> Control Rig is great for animating within Unreal Engine
> <br>It's FBIK is also great, but you can grab my [Anim Graph Node](https://github.com/Vaei/FBIK) that wraps the solver instead
> <br>The Aim Math is awesome too, but you can convert `RigUnit_AimBone.h` to a static C++ function instead
> <br>You can do the same for any other Control Rig functionality

I personally do not use Control Rig anymore - after adopting what I needed as an anim graph node or static function, Control Rig became redundant and a needless cost/consideration.

Epic strongly promotes Control Rig for it's capability to create animations within Unreal Engine, and it does that very well. There are valid use-cases for it, especially if you don't want to spend the time converting anything.

## Runtime Retargeting

> [!CAUTION]
> Just... don't.
> <br>Unless its a singleplayer game with very few characters
> <br>It is extremely demanding and will eat your performance
> <br>[Use Animation Templates instead](https://github.com/Vaei/LocoTips/wiki/Animation-Templates)

# Implementation

## Stage 1: Game Thread Caching

Anything you need to work with that belongs on a Game Thread Object such as a `UObject` or `AActor` should be retrieved and stored as a property.

```cpp
virtual void NativeUpdateAnimation(float DeltaTime) override;
```
<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/53d6afe3-d23d-48f8-9621-3f153720f348" />

> [!WARNING]
> We do not use Property Access here

## Stage 2: Worker Thread Processing

We use the properties we cached from Game Thread Objects here to compute various results we want to utilize in our Anim Graph.

```cpp
virtual void NativeThreadSafeUpdateAnimation(float DeltaTime) override;
```

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/cc36aad5-4248-46e2-870f-db6e9d4ef551" />

## Stage 3: Anim Graph

Now we use the result of the processed properties from the Worker Threads to apply to our Anim Graph Nodes.

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/04caed60-babb-42e3-a90a-04b43ff36ac4" />

# Advanced Implementation

You may notice that you lose fast path even from animation transitions, especially when using common nodes that reference the remaining animation state time, weight, etc.

You can retrieve these in C++, as well as in the bound functions for your Anim Graph Nodes. This is not covered here, but may be in the future if there is considerable demand.