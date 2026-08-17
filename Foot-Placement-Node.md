# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

> [!CAUTION]
> This node WILL crash your game

This node produces great results, unfortunately it guarantees players will crash while playing your game.

Epic did agree via UDN/EPS their checks were inappropriate in an entirely cosmetic node, then never fixed it.

Duplicate the node, remove the checks - change to ensure if you want - but primarily, add reinitialization pathing for when NaNs occur which are the primary source of checks.

## Reinitialization Path

This is how I implement reinitialization in my custom node:

```cpp
void FAnimNode_FootPlacement_Loco::ResetRuntimeData()
{
	PelvisData.Interpolation = Loco::FootPlacement::FPelvisRuntimeData::FInterpolationData();

	// Bone indices and curve names are cached by InitializeBoneReferences, which isn't guaranteed to run
	// again after a reset. Carry them over so a reset can't leave the node pointing at INDEX_NONE.
	const bool bLegSetupIsCurrent = LegsData.Num() == LegDefinitions.Num();
	TArray<Loco::FootPlacement::FLegRuntimeData, TInlineAllocator<2>> PreviousLegsData;
	if (bLegSetupIsCurrent)
	{
		PreviousLegsData.Append(LegsData);
	}

	LegsData.Reset();
	LegsData.SetNum(LegDefinitions.Num());

	for (int32 LegIndex = 0; LegIndex < LegsData.Num(); ++LegIndex)
	{
		Loco::FootPlacement::FLegRuntimeData& LegData = LegsData[LegIndex];
		LegData.Idx = LegIndex;
		LegData.Interpolation = Loco::FootPlacement::FLegRuntimeData::FInterpolationData();

		if (bLegSetupIsCurrent)
		{
			const Loco::FootPlacement::FLegRuntimeData& PreviousLegData = PreviousLegsData[LegIndex];
			LegData.Bones = PreviousLegData.Bones;
			LegData.SpeedCurveName = PreviousLegData.SpeedCurveName;
			LegData.DisableLockCurveName = PreviousLegData.DisableLockCurveName;
			LegData.DisableLegCurveName = PreviousLegData.DisableLegCurveName;
#if ENABLE_LOCO_FOOTPLACEMENT_DEBUG
			LegData.InputPose.BallToGround = PreviousLegData.InputPose.BallToGround;
			LegData.InputPose.FootToGround = PreviousLegData.InputPose.FootToGround;
#endif
		}
	}

#if ENABLE_LOCO_FOOTPLACEMENT_DEBUG
	DebugData.Init(LegDefinitions.Num());
#endif

	bIsFirstUpdate = true;
	bRuntimeDataNeedsReset = false;
}

bool FAnimNode_FootPlacement_Loco::WantsToPlant(
	const Loco::FootPlacement::FEvaluationContext& Context,
	const Loco::FootPlacement::FLegRuntimeData::FInputPoseData& LegInputPose) const
{
#if ENABLE_LOCO_FOOTPLACEMENT_DEBUG
	if (!CVarAnimNodeFootPlacementLocoEnableLock.GetValueOnAnyThread())
	{
		return false;
	}
#endif

	if ((PlantSettings.LockType == ELocoFootPlacementLockType::Unlocked) || FMath::IsNearlyZero(LegInputPose.LockAlpha))
	{
		return false;
	}

	const bool bPassesPlantDistanceCheck = LegInputPose.DistanceToPlant < PlantSettings.DistanceToGround;
	const bool bPassesSpeedCheck = LegInputPose.Speed < PlantSettings.SpeedThreshold;
	return bPassesPlantDistanceCheck && bPassesSpeedCheck;
}
```

## BUT WAIT

Even if you remove all the checks, there are function calls that *also* have checks.

Here is a screenshot from my own node where I fix the non-apparent checks, for your reference:

<img width="1161" height="761" alt="image" src="https://github.com/user-attachments/assets/6bb6542f-3920-4ebb-98da-615e1f311219" />
