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

To get started all you need to do is create a data asset, e.g. `UAnimData : public UDataAsset`. Add the properties that your Anim Instances will use. Both your Main Anim Instance and your Anim Layers will have access to this.

# Linking Data Assets

That's the best part - We don't link Data Assets. Data Assets can be state based instead of event based.

Anim Layers: `OnWeaponChanged()` -> `LinkAnimClassLayers(NewLayer)`
Data Assets: `GetCurrentDataAsset()`

# Thread Safety

You only ever access `UDataAsset` as `const UMyDataAsset`, you never write to it. Retrieve the current Data Asset from the game thread then read from it during a worker thread and you will retain thread safety and not crash.

# Main Anim Graph Implementation

Declare the following properties and functions:

```cpp
UPROPERTY()
TObjectPtr<const UAnimData> CurrentAnimData;

UPROPERTY(Transient, DuplicateTransient)
TObjectPtr<const UAnimData> PrevAnimData;

UFUNCTION(BlueprintPure, Category=Animation, meta=(BlueprintThreadSafe))
const UAnimData* GetCurrentAnimData() const
{
	return CurrentAnimData != nullptr ? CurrentAnimData.Get() : GetDefault<UAnimData>();
}

UPROPERTY(EditAnywhere, BlueprintReadWrite, Category=Properties)
bool bAnimDataChanged = false;

virtual void NativeThreadSafeLayerChanged() {}
```

This setup ensures you never have a `nullptr` for `AnimData()` so you don't need to bother null checking which gets clunky.

> [!WARNING]
> Do not expose `CurrentAnimData` to BP, it cannot read it from any thread safe function
> <br>`GetCurrentAnimData()` is required to access it in a thread safe function
> <br>However, you can optionally [add a property-like getter to remove the clunky node](todo)

In the ctor make sure to initialize these properties

```cpp
UMyAnimInstance::UMyAnimInstance()
	: CurrentAnimData(GetDefault<UAnimData>())
	, PrevAnimData(GetDefault<UAnimData>())
{}
```

Retrieve the current anim data from your character (or wherever)

```cpp
void UMyAnimInstance::NativeUpdateAnimation(float DeltaTime)
{
    CurrentAnimData = Character->GetCurrentAnimData();
    Super::NativeUpdateAnimation(DeltaTime);  // Only required if inheriting something other than UAnimInstance

    // Retrieve game thread properties
}
```

Example implementation on Character

```cpp
const UAnimData* GetCurrentAnimData()
{
    // return bHasPistol ? PistolAnimData : UnarmedAnimData;
    return GetCurrentWeapon() ? GetCurrentWeapon()->AnimData : UnarmedAnimData;
}
```

Utilize the AnimData

```cpp
void UMyAnimInstance::NativeThreadSafeUpdateAnimation(float DeltaTime)
{
    bAnimDataChanged = CurrentAnimData != PrevAnimData;
    if (bAnimDataChanged)
    {
        NativeThreadSafeAnimDataChanged();
    }

    Super::NativeThreadSafeUpdateAnimation(DeltaTime);  // Only required if inheriting something other than UAnimInstance

    // DO WORK, e.g.:
    SomeInterpAlpha = FMath::FInterpTo(SomeInterpAlpha, SomeInterpGoal, GetCurrentAnimData()->InterpGoalRate);

    PrevAnimData = CurrentAnimData;
}
```

# Linked Layer Graph Implementation

In your `UMyAnimLayer : public UAnimInstance`

Declare these functions:

```cpp
UFUNCTION(BlueprintPure, Category=Animation, meta=(BlueprintThreadSafe))
bool HasValidMainAnim() const;

UFUNCTION(BlueprintPure, Category=Animation, meta=(BlueprintThreadSafe))
UMyAnimInstance* GetMainAnim() const;

UFUNCTION(BlueprintPure, Category=Animation, meta=(BlueprintThreadSafe))
const UAnimData* GetCurrentAnimData() const;
```

Implementation:

```cpp
bool UMyAnimLayer::HasValidMainAnim() const
{
	UAnimInstance* AnimInstance = GetProxyOnAnyThread<FAnimInstanceProxy>().GetSkelMeshComponent()->GetAnimInstance();
	if (!AnimInstance)
	{
		return false;
	}

	const UMyAnimInstance* MainInstance = Cast<UMyAnimInstance>(AnimInstance);
	if (!MainInstance)
	{
		return false;
	}

	if (!MainInstance->GetCurrentAnimData())
	{
		return false;
	}

	return true;
}

UMyAnimInstance* UMyAnimLayer::GetMainAnim() const
{
	UAnimInstance* AnimInstance = GetProxyOnAnyThread<FAnimInstanceProxy>().GetSkelMeshComponent()->GetAnimInstance();
	return CastChecked<UMyAnimInstance>(AnimInstance);
}

const UAnimData* UMyAnimLayer::GetCurrentAnimData() const
{
	return GetMainAnim()->GetCurrentAnimData();
}
```

> [!WARNING]
> `HasValidMainAnim()` exists because it can return `false` in `NativeInitializeAnimation()`

# All Done!

> [!IMPORTANT]
> You're ready to go. You can now safely access your anim data anywhere, without any need to null check
> <br>Any continued reading is entirely optional

## 