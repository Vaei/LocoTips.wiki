# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

> [!CAUTION]
> Unreal Engine does not have a Notify System that is guaranteed to trigger

# Preface

This must be surprising to hear. Surely you have built robust systems with notifies for reloading, changing movement modes, and many other gameplay critical systems.

And surely you have heard the age-old adage "Animation should not drive gameplay" to some effect.

A lot of modern developers now decry this adage because of notifies. They think it is OK to have montages drive gameplay. They think it is the exception.

It is not.

## Its Lying in Wait

You have nearly finished your game. You have filled your world(s). And now either yourself, your testers, or your players have started complaining about bugs.

Maybe you got stuck in `MOVE_Flying` movement mode after a montage despite your notify putting you back in `MOVE_Falling`. Or your Evade's invulnerability frames sometimes don't work. Or your reload never provided the ammo.

# The Problem

There are two types of notifies. `Queued` notifies and `Branching Point` notifies.

Queued notifies can be dumped if there is too much going on. This happens reasonably often and a lot of people already know this.

`Branching Point` notifies technically are guaranteed to trigger. Except... only 1 branching point notify per frame will trigger.

When you have a finished game with complex combat, can you be certain you will never have 2 critical notifies fire on the same frame?

You cannot. It caught us on Legacy: Steel & Sorcery.

# The Solution

Remember the adage? Don't let your animation drive your gameplay.

The triggering of an animation montage stems from gameplay. When you trigger the montage the simplest solution to this is to start a timer to do what your notify previously did.

This is an extremely simple implementation, but its reliable.

A better implementation is to parse the montage for any notifies of a specific type, and then call their trigger functions based on a timer.

However, there are many considerations to be handled here - what if the montage ends, or some other state should invalidate this "notify". Or we change montage sections.

I created Play Montage nodes that gather these notifies and manages the timers alongside the notifies, with support for notify states. It also has further functionality such as optionally guaranteeing a notify will trigger even if you offset the start time beyond where the notify lies, and optionally ensuring notifies trigger even if the montage ends before it reaches them.

You can get [PlayMontagePro](https://github.com/Vaei/PlayMontagePro) here for free.

# The Technical Low-Down

## TL;DR

> [!CAUTION]
> A high DeltaTime means Notifies get skipped because animation is not sufficiently relevant on the next update

Notifies are tied to the current weight, which is affected by the blend in and out of the montage.

The weight is updated on render tick, so if your frame rate is low, a significant delta can occur, which means the weight becomes 0 and any notifies between that frame will be skipped over.

In other words, if your game _ever_ hitches, or is simply running at a low fps due to your player's device being a potato, the experience will be unreliable and often very poor and buggy, if you use anim notifies for gameplay critical events.

## Updating Montages

This is what ticks your current montage:

```cpp
void UAnimInstance::Montage_UpdateWeight(float DeltaSeconds)
{
	// [...snip...]

	for (int32 I=0; I<MontageInstances.Num(); ++I)
	{
		if ( MontageInstances[I] )
		{
			MontageInstances[I]->UpdateWeight(DeltaSeconds);
		}
	}
}
```

`FAnimMontageInstance::UpdateWeight()` calls `Blend.Update(DeltaTime);` then `NotifyWeight = Blend.GetBlendedValue();`, which means it is incrementing the `NotifyWeight` by `DeltaTime`.

Then during `FAnimMontageInstance::Advance()` it calls `HandleEvents()` which adds any Queued or Branching Point notifies.

### Queued

This is how it adds `Queued` notifies:

```cpp
AnimInstance->NotifyQueue.AddAnimNotifies(NotifyContext.ActiveNotifies, NotifyWeight);
```

Notice that it is passing in that same `NotifyWeight`.

`AddAnimNotifies()` simply falls through to `AddAnimNotifiesToDest()`. This is where all of the filtering logic is performed, including `bTriggerOnFollower`, `bTriggerOnDedicatedServer`, `NotifyTriggerChance`, `NotifyFilterLOD`, **and most critically** `TriggerWeightThreshold`.

This is the condition:

```cpp
if (bPassesDedicatedServerCheck && Notify->TriggerWeightThreshold <= InstanceWeight && PassesFiltering(Notify) && PassesChanceOfTriggering(Notify))
```

Now we see the issue with clarity. `Notify->TriggerWeightThreshold <= InstanceWeight`. We updated `InstanceWeight` from `DeltaTime`.

A long `DeltaTime` means that the notify potentially gets evaluated long after the notify was intended to be called. Your framerate affects whether notifies can trigger or not.

### Branching Point

Only branching point notifies will trigger regardless of frame rate, however, only 1 per frame, so if 2 occur on the same frame, then one of these will not trigger.

Epic spells this limitation out for us:

```cpp
void UAnimMontage::AddBranchingPointMarker(FBranchingPointMarker TickMarker, TMap<float, FAnimNotifyEvent*>& TriggerTimes)
{
	// Add Marker
	BranchingPointMarkers.Add(TickMarker);

	// Check that there is no overlapping marker, as we don't support this.
	// This would mean one of them is not getting triggered!
	FAnimNotifyEvent** FoundNotifyEventPtr = TriggerTimes.Find(TickMarker.TriggerTime);
	if (FoundNotifyEventPtr)
	{
		UE_ASSET_LOG(LogAnimMontage, Warning, this, TEXT("Branching Point '%s' overlaps with '%s' at time: %f. One of them will not get triggered!"),
			*Notifies[TickMarker.NotifyIndex].NotifyName.ToString(), *(*FoundNotifyEventPtr)->NotifyName.ToString(), TickMarker.TriggerTime);
	}
	else
	{
		TriggerTimes.Add(TickMarker.TriggerTime, &Notifies[TickMarker.NotifyIndex]);
	}
}
```