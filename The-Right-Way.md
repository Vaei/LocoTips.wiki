# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

# Intro

> [!IMPORTANT]
> There are serious caveats to not building your locomotion system the right way

When learning these caveats as you progress you often have to decide between starting over or incurring the debt

Severe performance cost is common when you run into this, and/or a lack of re-usability or ability to extend without significant rework.

# Blueprint or C++

Locomotion systems might appear to be a visual task and suited to blueprint development after you've spent some time working in the anim graphs, but it needs to be said:

> [!CAUTION]
> Locomotion Systems cannot be built well in Blueprint and require C++

You can of course build your single player hobby project with 5 characters fully in BP, and when you are learning you should do exactly this for the iteration times.

For an actual game, running your animation in a virtual machine is _extremely_ expensive. Blueprint runs in a virtual machine. This cost adds up when it spans multiple characters and you require budget for other things.

***
### WORK IN PROGRESS