# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

# Sweep For Wall

> [!NOTE]
> There is no wrong or right way to do this, but this is how I do it

## Determining Intent

> [!NOTE]
> Normalize the result to 2D `GetSafeNormal2D()`

If we're Bot Controlled and we have a Focus Target, use the direction to our Focus Target.

Otherwise, use our current acceleration from the `UCharacterMovementComponent`.
# Determining Momentum
We compute `Momentum` like so to factor incline if we're moving on the ground:
```cpp
return IsMovingOnGround() ? Velocity : FVector(Velocity.X, Velocity.Y, 0.f);
```
## Wall Sweep Direction
If we are Bot Controlled and Intent is not Zero, use Intent, otherwise use Momentum.

Otherwise, if Momentum is not Zero, use Momentum, otherwise use Intent.

Players prefer Momentum. Bots prefer Intent.
## Wall Hit
We adjust our `SweepDistance` based on our `Momentum` magnitude. For great control use a `UCurveFloat` and feed it `Momentum.Size()`. This allows Sprinting to search further ahead which can be important for vaulting in particular.

Walls are often pre-cursors to ledges, so we look for walls that start _above_ us as well as where we currently are. So we lift the capsule upward. This also means we don't detect anything that is around knee height.

We would also be starting in penetration if we use our current location, we want to pull the capsule back behind us.

<img style="height: auto; max-width: 100%;" alt="WallHit" src="https://github.com/user-attachments/assets/be229d25-8281-4126-a4f5-16fa280748bd" />

> [!TIP]
> Expose some parameters to make your sweeps adjustable

That's it - Easy.