# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

> [!CAUTION]
> WORK IN PROGRESS

# Data Assets vs Anim Layers

> [!IMPORTANT]
> You probably don't want [Anim Layers](https://github.com/Vaei/LocoTips/wiki/Anim-Layers)
> <br>You want Data Assets instead

However, this is not always the case. Anim Layers certainly have a place in your locomotion system.

# Critical Distinction

> [!TIP]
> You **can** use an **Anim Layer** instead of a **Data Asset**
> <br>You can **not** use a **Data Asset** instead of an **Anim Layer**

A good locomotion system uses **both**.

If you read about [Anim Layers](https://github.com/Vaei/LocoTips/wiki/Anim-Layers) you already know Lyra is largely responsible for the wide-spread misuse of Anim Layers.

# What is a Data Asset

_In the context of a locomotion system_

A Data Asset is a derived `UDataAsset`. It has some properties. That's it.

A Data Asset holds references to animation sequences, blendspaces, parameters, etc. that your other systems utilize. Data Assets do not run any logic themselves, do not host any anim nodes themselves. Your actual Anim Layers will often utilize Data Assets.

# Anim Graph Implementation

TODO

# Linking Data Assets

We don't link Data Assets. That is the best part. Data Assets can be state based instead of event based.

TODO

# Thread Safety

You only ever access `UDataAsset` as `const UMyDataAsset`, you never write to it. Retrieve the current Data Asset from the game thread then read from it during a worker thread and you will retain thread safety and not crash.