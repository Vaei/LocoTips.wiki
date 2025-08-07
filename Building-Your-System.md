# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

> [!IMPORTANT]
> This page assumes you have read the following:
> <br>[Anim Layers](https://github.com/Vaei/LocoTips/wiki/Anim-Layers)
> <br>[Data Assets](https://github.com/Vaei/LocoTips/wiki/Data-Assets)

# Property Types

_Categorizing property types will assist our terminology and understanding going forward._

## Settings

These specify anything the system needs to know about related to how it is used.

e.g. `DistanceMatchingCurveName`, `IdleStateName`

> [!NOTE]
> Settings are stored on Data Assets **only**

## Parameters

These change the behaviour of locomotion system components, and include references to your animations.

e.g. `IdleAnimationSequence`, `LeanBlendSpace`, `AimOffset` `AimOffsetInterpolationRate`, `MaxSlopeWarpAngle`

> [!NOTE]
> Parameters are stored on Data Assets **only**

## Properties

These store the current state of our locomotion system. Properties sometimes get bound to anim graph nodes to drive alpha, enabled state, etc.

e.g. `CurrentStateTime`, `CurrentStartTime`, `bHasValidAimOffset`, `TimeSinceWeaponFired`, `SlopeWarpAlpha`, `bEnableFootIK`

> [!NOTE]
> Properties are stored on the Main Anim Instance and Anim Layer

## States

These store the current state the character is in.

e.g. `bIsStrafing`, `bIsAimingDownSights`, `bIsWallRunning`

> [!NOTE]
> States are stored on the Main Anim Instance
> <br>States are often retrieved from the Main Anim Instance by Anim Layers

# Animation Templates

Both your Main Anim Instance and Locomotion Anim Layer can be an animation template. Animation templates are not bound to any skeleton. You can build your locomotion system to completion in a plugin _that has no skeleton available_.

Animation templates have one drawback; blend profiles are not yet supported (remains true as of 5.6). For a lot of projects this isn't a big deal.

Animation templates are highly reusable. It is entirely up to you how you want to build your system.

## Advanced Templates

Your Procedural Anim Layer can be an anim template if the nodes you require are compatible with anim templates. Many are not. FABRIK is not. For most users it is completely fine to build your Procedural Anim Layer bound to your skeleton as a non-template.

> [!TIP]
> I copy/paste the engine's FABRIK node and any others that are not supported into my plugin and refactor it to support anim templates but it is not a simple task and not covered here - but it allows me to build my entire system completely skeleton agnostic. In this case, the bone references used are UE5 Manny's, even though there is no skeleton present (they are simply entered as strings), then if I need to use it with a different system I duplicate the Procedural Anim Layer and rename, and link that one instead

# Main Anim Instance

# Anim Layer Interface

Create an animation layer interface with two groups. `Procedural` and `Locomotion`. You should not require any other groups.

> [!NOTE]
> I use a separate interface for `Procedurals` and `Locomotion`
> <br>This is for organization and to keep each Anim Layer tidy but it is optional

> [!WARNING]
> Groups are not categories, do not try to categorize each layer state using groups
> <br>Each unique group is an entire additional linked animation instance

# Main Anim Graph

Build your state machines here. Instead of implementing the logic within your states, use the Locomotion Layer States instead.

Add the Procedural Layer States where appropriate for whatever procedurals you want to perform, e.g. `LegIK`.

This is an example from my own system:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/fc8eb914-06fd-42ad-b30c-fd77e7fe961c" />

This is what the `Start` state looks like:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/0d340ae3-0af9-4d8a-a857-ab0a1517b025" />

After the Locomotion graph runs, I have further Procedural states:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/1933116a-670f-4697-8742-ed4ae129a0b0" />

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/1b673572-89f0-4ded-b116-d1a1a69d6a61" />

> [!NOTE]
> `AimOffsetState` and `PointingState` use aim offsets and blendspaces, they use local space instead of component space graph nodes, so they go under `Locomotion`
> <br>`HandProcedural` specifies bones and uses component space graph nodes, so they go under `Procedural`

# Procedural Anim Layer

This is the `Procedural` Anim Layer Group. Here you implement the Procedural Layer States that you added to your Main Anim Instance.

Create an Anim Layer for your procedurals. This is a layer that largely uses component space nodes instead of local space nodes, such as `FABRIK`, `Foot Placement`, `Leg IK`, `Transform (Modify) Bone`, etc. and generally references a bone on a skeleton.

This layer generally gets linked once. Imagine you have a human running UE5 Manny skeleton. Probably you have a generic implementation of a procedural layer and you link it on begin play then never think about it again.

However, if you have a horse or a dog, or a non-UE5 skeleton, then you will create a version of this layer specific to them, and link that instead.

> [!NOTE]
> For most projects this is all it boils down to
> <br>However some projects may have significant changes in game state that require different procedurals to be used

This is an example from my own system showing the `StartWarp` state you saw above:

<img style="height: auto; max-width: 100%;" alt="UnrealEditor-Win64-DebugGame_2025-07-31_13-32-06" src="https://github.com/user-attachments/assets/6159f1a7-1b06-4a99-abf8-5a4200b6e63c" />

# Locomotion Anim Layer

This is the `Locomotion` Anim Layer Group. Here you implement the Locomotion Layer States that you added to your Main Anim Instance.

This is an example from my own system showing the `Start` state you saw above:

<img style="height: auto; max-width: 100%;" alt="UnrealEditor-Win64-DebugGame_2025-07-31_13-30-10" src="https://github.com/user-attachments/assets/70d3b01f-438f-49e8-8bea-6ee79f97dac4" />

# Next Steps

1. Learn how to [Structure your System](https://github.com/Vaei/LocoTips/wiki/Structuring:-Fast-Path,-Worker-Threads,-Performance)
1. Implement [Anim Data Assets](https://github.com/Vaei/LocoTips/wiki/Anim-Data-Assets)
1. Optional: Implement [Animation States](https://github.com/Vaei/LocoTips/wiki/Animation-States)