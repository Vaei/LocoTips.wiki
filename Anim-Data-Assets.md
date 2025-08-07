# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

# Anim Data Assets vs Anim Layers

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

# What is an Anim Data Asset

_In the context of a locomotion system_

An Anim Data Asset is a derived `UDataAsset`. It has some properties. That's it.

A Data Asset holds references to animation sequences, blendspaces, parameters, etc. that your other systems utilize. Data Assets do not run any logic themselves, do not host any anim nodes themselves. Your actual Anim Layers will often utilize Data Assets.

To get started all you need to do is create a data asset, e.g. `UAnimData : public UDataAsset`. Add the properties that your Anim Instances will use. Both your Main Anim Instance and your Anim Layers will have access to this.

## Example Anim Data Asset

This is an Anim Data Asset from my own project:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/5f686eb9-debc-422a-b9a5-315fcd08eec3" />

# Linking Data Assets

That's the best part - We don't link Data Assets. Data Assets can be state based instead of event based.

Anim Layers: `OnWeaponChanged()` -> `LinkAnimClassLayers(NewLayer)`
Data Assets: `GetCurrentDataAsset()`

# Thread Safety

You only ever access `UDataAsset` as `const UMyDataAsset`, you never write to it. Retrieve the current Data Asset from the game thread then read from it during a worker thread and you will retain thread safety and not crash.

# Implementation

> [!CAUTION]
> These extent to which this can be implemented in Blueprint has not been tested
> <br>If you have tried this, and either succeeded or gotten stuck:
> <br>Feel free to `@vaei` on [Unreal Source Discord](https://discord.com/invite/unrealsource) in the `#ue5-general` channel

## Main Anim Graph Implementation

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

virtual void NativeThreadSafeAnimDataChanged() {}  // Optional - I cache some stuff here in my project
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

## Linked Layer Graph Implementation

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

Define these functions:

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
> <br>During `NativeInitializeAnimation()` you should actually get it from the game thread `GetOwningComponent()->GetAnimInstance()`

# Caveats

When you load in and Begin Play there may be a noticeable T-Pose for a frame or two.

No reasonable game allows your mesh to render immediately and as such, it is considered a non-issue.

Hide the character, perform initialization (e.g. receive player state, player controller), then maybe give it 0.2-0.5s extra, then show the character and load it in using a Niagara 'spawn in' effect. It only takes a brief moment for the player, but you won't see anything, and it looks good.

# All Done!

> [!IMPORTANT]
> You're ready to go. You can now safely access your anim data anywhere, without any need to null check
> <br>Any continued reading is entirely optional

# Advanced Tooling

## Custom K2 Node Property Getter

The `GetCurrentAnimData()` is quite clunky:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/6b5d5181-1a4f-45c5-ac44-63a0bdc38be0" />

Here is a tiny and tidy node you can add to an `UncookedOnly` module with `PreDefault` `LoadingPhase`.

It looks like this:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/e48cdbf1-a8e9-40e6-a5d5-9b620fd0246f" />

And you grab it like this:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/1761b9ce-62b6-4226-8762-e2fb9431047b" />

> [!NOTE]
> [Get it here - Created in 5.6 and is not likely to be updated](https://gist.github.com/Vaei/d678e9926c0e66252b8b59736a989f21)

This is what my `Build.cs` has, however not all of these may be necessary for the node:

```csharp
PublicDependencyModuleNames.AddRange(
    new string[]
    {
        "Core",
        "AnimGraph", 
        "MyModuleContainingMyAnimInstance",
        "GameplayTags",
    }
);

PrivateDependencyModuleNames.AddRange(
    new string[]
    {
        "CoreUObject",
        "Engine",
        "UnrealEd",
        "AnimationCore",
        "BlueprintGraph",
        "AnimGraphRuntime",
    }
);
```

## Editor Utilities

Anim Data Assets can be really fast to setup once you create some custom tooling.

My own project has the following functionality for processing Anim Data Assets:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/5a4598c1-5e35-4aa7-bfa9-3707909eb559" />

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/8bb77277-0f18-4d4c-9ebb-5b869ab4ac18" />

This allows me to duplicate a data asset and then manage it's data, or bulk replace using replace/with. It takes only moments so long as the animation names align.

You can also create tools that populate all properties and allow selectively transferring them.

Here is my function for copying properties from one data asset to another. You can use this as a building block to create your own tools.

```cpp
bool UMyEditorLib::CopyDataAssetProperties_Internal(const UDataAsset* Source, UDataAsset* Target)
{
	bool bCopiedAny = false;
	
	constexpr EFieldIterationFlags FieldItrFlags = EFieldIterationFlags::IncludeSuper;
	for (TFieldIterator<FProperty> PropertyIt(Source->GetClass(), FieldItrFlags); PropertyIt; ++PropertyIt)
	{
		const FProperty* Property = *PropertyIt;
		const FName PropertyName = Property->GetFName();
		const FProperty* const TargetProperty = FindFProperty<FProperty>(Target->GetClass(), PropertyName, FieldItrFlags);

		const void* SourceData = Property->ContainerPtrToValuePtr<void>(Source);

		// Set the property on the target if it exists
		if (TargetProperty && TargetProperty->SameType(Property))
		{
			void* TargetData = TargetProperty->ContainerPtrToValuePtr<void>(Target);
			Property->CopyCompleteValue(TargetData, SourceData);

			bCopiedAny = true;
		}
	}

	return bCopiedAny;
}
```