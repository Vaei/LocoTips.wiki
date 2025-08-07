# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

> [!CAUTION]
> WORK IN PROGRESS

> [!IMPORTANT]
> Pose Driver is Epic's bone-based version of Corrective Morph Targets

Pose Driver is used to correct bone deformations, in particular at extreme angles.

If you look at UE5 Manny's Post-Process AnimBP you will see the setup.

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/3eed7f59-f507-4b38-b205-2243ecd844e8" />

If you open any of his animations you can toggle the Post-Process on/off to see the before/after. The result you're seeing is Pose Driver in action.

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/ac7892cc-f405-4292-b4e3-c496d7b4201b" />

> [!NOTE]
> Epic also include procedural rotation of the twist bones in their setup which is a separate system

# Pose Driver Setup

> [!IMPORTANT]
> We will cover how to add Pose Driver setup to your own character for great deformations

> [!WARNING]
> This is a tedious and mind numbing process that benefits greatly from patience, care, expertise, and at least a vague knowledge of anatomy
> <br>If you have a technical artist, this task is suitable for them

> [!TIP]
> A sane person will have a way to mirror these poses instead of doing them separately for left/right side

## Corrective Bones

There isn't much to cover here. Which corrective bones you add to your character depends on your character. For most characters it will suffice to reproduce the setup Manny has 1:1, especially if you are not overly familiar with this process.

However you choose to do it, add corrective bones that can manipulate the surface surrounding the joint, in a way that resolves poor deformation. Definitely look at Manny to see how Epic achieve this so you can understand what the goal is for your own character. You may want to disable his post-process when you're moving the corrective joints around.

## Animations

Navigate to the folder that contains the poses for UE5 Manny: `[path]/Characters/Mannequin/Rig/Poses/Manny

You will get a good starting point by reproducing those animations with similar poses, then correcting them. You don't have to reproduce this 1:1, do what works for your own character (only you can determine this).

> [!TIP]
> When observing Manny's animation you will see it interpolate between poses but don't let it fool you
> <br>If you look at the first pose its at `0.041666r` seconds because the file frame-rate is 24 and `1/24=0.041666r`
> <br>This means you should create the poses 1 frame apart, without any frames in between, you will get the same result in Unreal

Here is a preview from my own character with the poses being generated in Maya for `calf_l_anim`:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/a312214a-b803-4a70-b04b-10d9b439329b" />
