# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

> [!CAUTION]
> WORK IN PROGRESS

# Data Layers vs Anim Layers

> [!IMPORTANT]
> You don't want [Anim Layers](https://github.com/Vaei/LocoTips/wiki/Anim-Layers)
> <br>You want Data Layers instead

However, this is not always the case. Anim Layers certainly have a place in your locomotion system.

# Critical Distinction

> [!TIP]
> You **can** use an **Anim Layer** instead of a **Data Layer**
> <br>You can **not** use a **Data Layer** instead of an **Anim Layer**

A good locomotion system uses **both**.

If you read about [Anim Layers](https://github.com/Vaei/LocoTips/wiki/Anim-Layers) you already know Lyra is largely responsible for the wide-spread misuse of Anim Layers.

# What is a Data Layer

A Data Layer is literally a derived `UDataAsset`. It has some properties. That's it.

> [!NOTE]
> I have titled them "Data Layer" because they are used where many people use an Anim Layer incorrectly

A Data Layer holds references to animation sequences, blendspaces, parameters, etc. that your other systems utilize. Data Layers do not run any logic themselves, do not host any anim nodes themselves. Your actual Anim Layers will often utilize Data Layers.

# Piecing it Together

## Property Types

_Categorizing property types will assist our terminology and understanding going forward._

### Settings

These specify anything the system needs to know about related to how it is used.

e.g. `DistanceMatchingCurveName`, `IdleStateName`

> [!NOTE]
> Settings are stored on Data Layers **only**

### Parameters

These change the behaviour of locomotion system components, and include references to your animations.

e.g. `IdleAnimationSequence`, `LeanBlendSpace`, `AimOffset` `AimOffsetInterpolationRate`, `MaxSlopeWarpAngle`

> [!NOTE]
> Parameters are stored on Data Layers **only**

### Properties

These store the current state of our locomotion system. Properties sometimes get bound to anim graph nodes to drive alpha, enabled state, etc.

e.g. `CurrentStateTime`, `CurrentStartTime`, `bHasValidAimOffset`, `TimeSinceWeaponFired`, `SlopeWarpAlpha`, `bEnableFootIK`

> [!NOTE]
> Properties are stored on the Main Anim Instance and Anim Layer

### States

These store the current state the character is in.

e.g. `bIsStrafing`, `bIsAimingDownSights`, `bIsWallRunning`

> [!NOTE]
> States are stored on the Main Anim Instance
> <br>States are often retrieved from the Main Anim Instance by Anim Layers

## Animation Templates

Both your Main Anim Instance and Locomotion Anim Layer can be an animation template. Animation templates are not bound to any skeleton. You can build your locomotion system to completion in a plugin _that has no skeleton available_.

Animation templates have one drawback; blend profiles are not yet supported (remains true as of 5.6). For a lot of projects this isn't a big deal.

Animation templates are highly reusable. It is entirely up to you how you want to build your system.

### Advanced Templates

Your Procedural Anim Layer can be an anim template if the nodes you require are compatible with anim templates. Many are not. FABRIK is not. For most users it is completely fine to build your Procedural Anim Layer bound to your skeleton as a non-template.

> [!TIP]
> I copy/paste the engine's FABRIK node and any others that are not supported into my plugin and refactor it to support anim templates but it is not a simple task and not covered here - but it allows me to build my entire system completely skeleton agnostic. In this case, the bone references used are UE5 Manny's, even though there is no skeleton present (they are simply entered as strings), then if I need to use it with a different system I duplicate the Procedural Anim Layer and rename, and link that one instead

## Main Anim Instance

## Anim Layer Interface

Create an animation layer interface with two groups. `Procedural` and `Locomotion`. You should not require any other groups.

> [!WARNING]
> Groups are not categories, do not try to categorize each layer state using groups
> <br>Each unique group is an entire additional linked animation instance

## Main Anim Graph

Build your state machines here. Instead of implementing the logic within your states, use the Locomotion Layer States instead.

Add the Procedural Layer States where appropriate for whatever procedurals you want to perform, e.g. `LegIK`.

This is an example from my own system.

<img width="1174" height="520" alt="image" src="https://github.com/user-attachments/assets/fc8eb914-06fd-42ad-b30c-fd77e7fe961c" />


## Procedural Anim Layer

This is the `Procedural` Anim Layer Group.

Create an Anim Layer for your procedurals. This is a layer that largely uses component space nodes instead of local space nodes, such as `FABRIK`, `Foot Placement`, `Leg IK`, `Transform (Modify) Bone`, etc. and generally references a bone on a skeleton.

This layer generally gets linked once. Imagine you have a human running UE5 Manny skeleton. Probably you have a generic implementation of a procedural layer and you link it on begin play then never think about it again.

However, if you have a horse or a dog, or a non-UE5 skeleton, then you will create a version of this layer specific to them, and link that instead.

> [!NOTE]
> For most projects this is all it boils down to
> <br>However some projects may have significant changes in game state that require different procedurals to be used

## Locomotion Anim Layer

This is the `Locomotion` Anim Layer Group


# Thread Safety

You only ever access `UDataAsset` as `const UMyDataAsset`, you never write to it. Retrieve the current data layer from the game thread then read from it during a worker thread and you will retain thread safety and not crash.