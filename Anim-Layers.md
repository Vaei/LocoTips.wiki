# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

> [!CAUTION]
> WORK IN PROGRESS

> [!IMPORTANT]
> Animation Layers are not suited to weapon switching
> <br>But they do have their use

> [!NOTE]
> Lyra has different Anim Layers for each weapon. There is a Rifle layer and a Pistol layer, etc.
> <br>This shows their intent - that Anim Layers are suited to weapon switching

**However, they have since said on UDN to not use it this way.**

_Credit to Cedric 'eXi' Neukirchen for digging into this and sharing his findings_

# The Problem

If you are developing on a powerful computer, then you may not have noticed the frame hitch when you switch weapons and therefore layers.

If you swap the layer from an OnRep, the OnRep can trigger before the Main Anim Instance initializes the graph and the sub graph doesn't setup the counters, but uses the ones from the Main Anim Instance.

It will init the sub graph but never sync the counters properly, so it revisits every cached pose multiple times until the whole graph is finished.

When we build a locomotion system The-Right-Way :tm: we build it to execute as much logic as possible on worker threads to free up the game thread. The game thread exists only to cache properties for use in worker threads. Our animation poses update from worker threads also. However this heavy layer initialization occurs on the game thread.

It doesn't need to be this way. Epic can fix this if they want to. They can even make it link layers on worker threads. But they're now focused on AnimNext and it is unlikely we will see a solution.

# The Solution

> [!IMPORTANT]
> These problems with Anim Layers do not matter
> <br>Anim layers are not necessary or even desirable in this context, there is a **better** way:
> <br>[Data Layers](https://github.com/Vaei/LocoTips/wiki/Data-Layers)

# Control Rig

> [!CAUTION]
> Control Rig runs on a virtual machine (VM)
> <br>This VM has a high initialization cost and it initializes every time you switch layers!
> <br>Doubly whammy for the frame cost