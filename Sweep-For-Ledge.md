# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

# Sweep For Ledge

> [!IMPORTANT]
> Find a ledge to mantle onto
> <br>With lateral adjustments for diagonal-ish mantling

> [!TIP]
> This is not the "right way" to do this
> <br>It is only one of many ways
> <br>But it works well!
> <br>This page was created by converting my own internal documentation

> [!NOTE]
> We assume you have a wall already, generally from sweeping ahead

## Slope Hit
We check the wall to see if it is at an angle

<img style="height: auto; max-width: 100%;" alt="SlopeHitImg" src="https://github.com/user-attachments/assets/0654fdcf-6c86-4dc3-b038-ad05be059efa" />

We also ensure we cannot walk on this wall. We look farther ahead based on the slope hit angle, if there is one. This ensures we account for angled surfaces, that due to their angle, are technically farther away.
## Ledge Hit
`TraceStart` from `SlopeHit.ImpactPoint`, offset ahead based on our radius.
`TraceEnd` from `TraceStart` offset upwards based on our max ledge height and radius

<img style="height: auto; max-width: 100%;" alt="LedgeHitImg" src="https://github.com/user-attachments/assets/c2371552-fefa-4ae5-8dc4-ccfa6590a789" />

We ensure we can walk on (and mantle on) the resulting hit.
_If we cannot, we do not abort_
## Lateral Hit
_If the ledge hit is not valid, we enter here to find a valid ledge laterally_

We trace left then right. There are settings to determine if it takes the first valid hit for performance reasons, or if it performs both and takes the best option.

<img style="height: auto; max-width: 100%;" alt="LateralHitImg" src="https://github.com/user-attachments/assets/edc7f674-dcbe-4168-afef-44dffea5272c" />

This tells us where we can mantle to if the area directly in front of us is not available. This accounts for tree branches, debris, uneven geometry, etc.
### Ledge Hit Round #2
We perform `LedgeHit` again, from the new lateral offset location.

_It may not be clear, if we don't do this, we might attempt to mantle somewhere that is unavailable_
# Attempt Mantle
_Now that we know we have a valid ledge we can attempt to Mantle it_

> [!NOTE]
> There are many height checks and so forth, but this focuses on sweeps
## Occupied Hit
_Is there room for us to fit on the ledge?_

We trace from the top of where our capsule will go, to the bottom of where our capsule will go.

However, we offset this up by 15% of our capsule's half height, to account for any uneven geometry.

> [!NOTE]
> This does mean overhead objects will prevent us from mantling even if we may have otherwise fit. We could do additional traces to accommodate this, but the performance overhead is generally not worth it.

<img style="height: auto; max-width: 100%;" alt="OccupiedHitImg" src="https://github.com/user-attachments/assets/50afe949-b96b-49f3-9786-0cf6256de0ef" />

## Walkable Hit
_Line trace to ensure we can walk where we're going_

`TraceStart` is the center of the `OccupiedHit` `TraceStart` and `TraceEnd`
`TraceEnd` is `LedgeHit.ImpactPoint`

<img style="height: auto; max-width: 100%;" alt="WalkableHitImg" src="https://github.com/user-attachments/assets/c695c671-d22a-4cef-9a03-f88bc4260a32" />

## Trajectory Hit
_We have to make sure we can actually traverse from our location to our destination_

If we didn't do this, hollow objects such as cargo containers would allow us to attempt to mantle inside of them if they are above us
### Forward Trajectory Hit
_This is a line trace - it is sufficient and cheaper_
We take our mid-point, then offset behind us to the rear of the capsule, but using the ledge's Z location as our `TraceStart`

For `TraceEnd` we simply use the ledge location.

<img style="height: auto; max-width: 100%;" alt="FwdTrajHitImg" src="https://github.com/user-attachments/assets/10153d12-f745-498a-a599-e8b7d7a83eda" />

_If we hit something, we abort_
### Upward Trajectory Hit
We sweep upwards, to ensure there is nothing above us that our head will hit

<img style="height: auto; max-width: 100%;" alt="UpTrajHitImg" src="https://github.com/user-attachments/assets/f6874a2c-9486-4ae6-9a24-c66288c51ce9" />