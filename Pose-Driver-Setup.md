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

This cartoon character only needs correctives for the upper arm, and would benefit sufficiently from correctives for the wrist.

> [!NOTE]
> In terms of visual fidelity, more correctives will give you better results up to a point
> <br>However adding unnecessary bones is ill-advised, and means your weights are distributed between too many bones
> <br>Cinematic quality characters may want a few extra, otherwise you generally should keep it to the minimum
> <br>It is also a lot of additional work to weight them all

Here you can see my character's bind pose:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/382422ed-3e9d-43e7-8901-72fb585a32a1" />

When lifting his arm his shoulder fails to preserve volume, collapsing in on itself:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/0d0ec2e6-54a9-42c0-87e2-fc108955de10" />

Adding correctives here would allow me to pull the shoulder back up to resolve it's original form. When rotating the arm forward or back it could use an improvement too, so we need 3 corrective bones to resolve the up/fwd/back deformations. I didn't feel the need to add a down corrective for this character, utilizing 3 bones instead of 4.

The wrist would benefit also, so I added these 5 bones in total:

> [!NOTE]
> UE5 Manny has corrective bones under the limb itself instead of the twist bones
> <br>The post process ABP Control Rig handles the rotation of the corrective bone root bones

<img width="571" height="465" alt="image" src="https://github.com/user-attachments/assets/360aa554-ad81-4917-a5ac-7244acc3028f" />

## Weighting

> [!TIP]
> Your best reference for weighting these is UE5 Manny himself
> <br>But lets cover the goals and the process

> [!WARNING]
> You should weight the twist bones before you weight corrective bones

I move the bone into a position where it starts to lose volume, and then I translate the corrective bone. Now I'm ready to paint the weight, and I can watch the corrective bone correct the form as I paint:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/b2cad289-854f-48ac-8ce9-1ce22e5c3de7" />

![maya_2025-08-11_13-07-55](https://github.com/user-attachments/assets/ad275a95-77f5-45b1-b83f-26f01bfacf51)

This is what I ended up with:

![maya_2025-08-11_13-09-29](https://github.com/user-attachments/assets/bcc47a6f-56d6-45b6-aaf1-998245901955)

> [!WARNING]
> You may think that this model may benefit from clavicle correctives as well
> <br>There is still volume not being preserved, however if I rotate the clavicle as well it is a non-issue
> <br>Don't make the mistake of removing weight from the clavicle onto the upper arm corrective bone
> <br>Nor the mistake of adding unnecessary correctives to the clavicle (they may be necessary for you)

_Repeat the process for the remaining bones until you're happy with the results_

### Result

Here is the wrist in an extreme pose, **without correctives** *then* **with correctives**

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/025ee854-e056-4eab-8389-ef0b0032ee91" />
<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/fee40509-00cf-49b9-86cc-306ecc4d80b9" />

## Animations

Navigate to the folder that contains the poses for UE5 Manny: `[path]/Characters/Mannequin/Rig/Poses/Manny`

You will get a good starting point by reproducing those animations with similar poses, then correcting them. You don't have to reproduce this 1:1, do what works for your own character (only you can determine this).

> [!TIP]
> When observing Manny's animation you will see it interpolate between poses but don't let it fool you
> <br>If you look at the first pose its at `0.041666r` seconds because the file frame-rate is 24 and `1/24=0.041666r`
> <br>This means you should create the poses 1 frame apart, without any frames in between, you will get the same result in Unreal

This is the second pose used for Manny's arm pose - a good example to start from:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/ff02e296-56c0-427a-bd86-6e1087ff6f02" />

So I reproduce the same pose for my character:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/1f1c7450-cb28-4720-aa54-2717ebbcd41b" />

Then I adjust the correctives for the pose to restore the volume to his shoulder:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/2a347d65-4222-4be7-9c97-ff19e7ac21f6" />

Then repeat for the rest one frame apart, and the same for the wrist, and my timeline looks like this:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/6643e02a-7ecf-4e7b-a674-57734703fece" />

> [!NOTE]
> Manny only has up and down wrist poses, but I have included forward and back for mine as well