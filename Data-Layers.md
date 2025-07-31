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

## Procedural Anim Layer

Create an Anim Layer for your procedurals. This is a layer that largely uses component space nodes instead of local space nodes, such as `FABRIK`, `Foot Placement`, `Leg IK`, `Transform (Modify) Bone`, etc. and generally references a bone on a skeleton.

This layer generally gets linked once. Imagine you have a human running UE5 Manny skeleton. Probably you have a generic implementation of a procedural layer and you link it on begin play then never think about it again.

However, if you have a horse or a dog, or a non-UE5 skeleton, then you will create a version of this layer specific to them, and link that instead.

> [!NOTE]
> For most projects this is all it boils down to
> <br>However some projects may have significant changes in game state that require different procedurals to be used

# Thread Safety

You only ever access `UDataAsset` as `const UMyDataAsset`, you never write to it. Retrieve the current data layer from the game thread then read from it during a worker thread and you will retain thread safety and not crash.