# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

# Preface

> [!IMPORTANT]
> Animation templates are not bound to a skeleton
> <br>You can build your entire system then re-use it for different characters

> [!NOTE]
> There isn't much to say about animation templates
> <br>They are an important part of a modern locomotion system, so they should be noted on this Wiki

Historically when building an Animation Blueprint in Unreal, we had to designate a skeleton that is assigned to it.

This meant that we had to duplicate, retarget, or build custom per-skeleton animation blueprints.

However, the overarching design of a system should not have to rely on a skeleton. Not until its time to assign specific animations. Epic realized this too in the end.

# Limitations

> [!WARNING]
> There are limitations with animation templates to be aware of

Blend Profiles are not supported with animation templates as of 5.6. This is not major, especially with the advent of [Dead Blending and Inertialization](https://github.com/Vaei/LocoTips/wiki/Inertialization)

Some nodes that require bone names to be specified are not compatible with anim templates. However, it is a non-issue if you [build your system the right way](https://github.com/Vaei/LocoTips/wiki/Building-Your-System)

# Should I use Animation Templates?

Almost always - **Yes**, unless the lack of Blend Profiles affects your goals.

> [!TIP]
> Animation Templates are Battle-Tested

You don't have to worry about walking into a trap. They are battle-tested, including by myself, we used them on Legacy: Steel & Sorcery.

# How to use Anim Templates

This is actually very simple. You select "template" when creating your animation blueprint.

<img width="430" height="539" alt="image" src="https://github.com/user-attachments/assets/91fb2e42-c7e3-4efd-9fff-7d030a948cab" />

Expose properties for your animation assets that you assign to your sequence players, etc.

> [!NOTE]
> This screenshot is shown for the sake of simplicity
> <br>Generally you should set the property to `Dynamic` and update it using `SetSequence()` or `SetSequenceWithInertialBlending()`

<img width="658" height="252" alt="image" src="https://github.com/user-attachments/assets/f3156244-4cec-4b25-8f84-133b20a0cf2e" />

Then when you're ready to assign it to a skeleton, right click your ABP and "Create Child Anim Blueprint with Skeleton"

<img width="349" height="641" alt="image" src="https://github.com/user-attachments/assets/bcc980cd-d481-4b06-9c2f-a8dd7b730e70" />

Then assign your animations to the child.

<img width="556" height="120" alt="image" src="https://github.com/user-attachments/assets/ca5759a7-3f62-4e04-9d4e-3e387077fc99" />

That's it.