# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

# A Tale as Old as Time

When building a locomotion system alongside a project, it tends to be a very iterative process.

We add an `Idle`, `Start`, `Stop`, `Cycle`, `Pivot` etc state machine.

Then we hook up an `Idle` animation to the `Idle` state machine, and so forth.

Shortly someone comes along and says "I've added `AimDownSights` and `Crouching`!"

So now our `Idle` state needs animations for `Idle` + `IdleCrouching` + `IdleAimDownSights` and maybe even `IdleCrouchingAimDownSights`.

And soon they come back and say something else... perhaps we now have walk slow, walk, jog, run, sprint...

Very quickly your locomotion system gets bloated with many properties, most duplicates with different names, and a bunch of selection spaghetti.

# The Missing Piece of the Puzzle

When we want to setup different weapon types, we will use a different [Anim Data Asset](https://github.com/Vaei/LocoTips/wiki/Anim-Data-Assets).

But we wouldn't do this for each stance (crouch), or each state (ADS). That is totally overkill, and it shifts the nightmare away from your selection spaghetti to something even worse.

What we effectively want, is the same thing, but only applied to specific states.

That is where Animation States come in.

Effectively we want to nest `[State]` -> `[Stance]` -> `[Animation/Struct]`

This pattern can look wildly different depending on your specific use-case and setup.

# Implementation

While I haven't used it myself, you can probably use the [Chooser Plugin](https://dev.epicgames.com/documentation/en-us/unreal-engine/dynamic-asset-selection-in-unreal-engine) for this.

I will share my own implementation, it is up to you how you implement animation states for yourself.

This is what they look like within my own system. It is very simple, doesn't require any additional content assets, and it is battle tested.

<img style="height: auto; max-width: 100%;" alt="UnrealEditor-Win64-DebugGame_2025-08-01_10-46-07" src="https://github.com/user-attachments/assets/26e9f388-b2e7-496b-9ea9-a1ec79b842f8" />

The biggest downside is the amount of boilerplate that it requires. It is also only available to C++. I personally tuck this away in a dedicated header/class.

You can steal the boilerplate from my [Simple Locomotion Plugin](https://github.com/Vaei/SimpleLocomotion) - Or use the plugin itself.

Direct link to `SimpleAnimSets`: [Header](https://github.com/Vaei/SimpleLocomotion/blob/main/Source/SimpleLocomotion/Public/SimpleSets.h) & [Source](https://github.com/Vaei/SimpleLocomotion/blob/main/Source/SimpleLocomotion/Private/SimpleSets.cpp)

On the surface this is a `TMap<AnimStateTag, TMap<StanceStateTag, Animation/Struct>>` - You can't actually nest TMaps like that, so we nest structs containing TMaps.

We also include `Fallbacks`. This simply means "if the current state/stance is not available, fallback to this one instead". By default every anim state will fallback to the default state, unless you specifically add a fallback mapping, e.g. you can make `State_AimDownSights` fallback to `State_SomethingElse` instead of `State_Default`.

We go a lot further than just states and stances. We include gaits, cardinals, and so forth. Refer to `SimpleLocomotion` for more examples.

## Usage

> [!IMPORTANT]
> While there is a lot of boilerplate under the hood - that boilerplate is reasonably organized
> <br>And what everyone actually interfaces with is tidy and spaghetti-less

With your Animation Player/Evaluator Animation Sequence set to `Dynamic` and you have an `OnUpdate` function bound:

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/fa7f5af7-7f54-48f0-b280-140c85313338" />

## How Things Work

The key to reducing the amount of per-struct work is this `FSimpleGetter`:

```cpp
/** Getter for Simple Animation Sets */
struct SIMPLELOCOMOTION_API FSimpleGetter
{
	static UAnimSequence* GetAnim(const FGameplayTag& KeyTag, const TMap<FGameplayTag, UAnimSequence*>& Anims,
		const TMap<FGameplayTag, FSimpleGameplayTagArray>& Fallbacks, ESetType SetType = ESetType::None)
	{
		// Return this anim if available
		if (UAnimSequence* const* Anim = Anims.Find(KeyTag))
		{
			return *Anim;
		}

		// Otherwise fallback to the closest available
		if (const FSimpleGameplayTagArray* Fallback = Fallbacks.Find(KeyTag))
		{
			for (const FGameplayTag& Tag : Fallback->GetGameplayTagArray())
			{
				if (UAnimSequence* const* Anim = Anims.Find(Tag))
				{
					return *Anim;
				}
			}
		}

		// If this is an AnimState and no fallbacks are provided, return the default state
		if (SetType == ESetType::AnimState)
		{
			UAnimSequence* const* Anim = Anims.Find(FSimpleTags::Simple_State_Default);
			if (ensure(Anim))  // Did we accidentally mark as AnimState?
			{
				return *Anim;
			}
		}

		// No available anim
		return nullptr;
	}

	/**
	 * Get the set of animations for the specified key tag
	 * 
	 * @param KeyTag The tag to look up
	 * @param Sets The map of sets to search
	 * @param Fallbacks The map of fallback tags to search if the key tag is not found
	 * @param SetType For AnimStates use an automatic fallback to default state if no fallbacks are provided
	 * @return Pointer to the set of animations, or nullptr if not found
	 */
	template<typename T>
	static const T* GetSet(const FGameplayTag& KeyTag, const TMap<FGameplayTag, T>& Sets, const TMap<FGameplayTag,
		FSimpleGameplayTagArray>& Fallbacks, ESetType SetType = ESetType::None)
	{
		// Return this set if available
		if (const T* Set = Sets.Find(KeyTag))
		{
			return Set;
		}

		// Otherwise fallback to the closest available
		if (const FSimpleGameplayTagArray* Fallback = Fallbacks.Find(KeyTag))
		{
			for (const FGameplayTag& FallbackTag : Fallback->GetGameplayTagArray())
			{
				if (const T* Set = Sets.Find(FallbackTag))
				{
					return Set;
				}
			}
		}

		// If this is an AnimState and no fallbacks are provided, return the default state
		if (SetType == ESetType::AnimState)
		{
			const T* DefaultSet = Sets.Find(FSimpleTags::Simple_State_Default);
			if (ensure(DefaultSet))  // Did we accidentally mark as AnimState?
			{
				return DefaultSet;
			}
		}

		// No available set
		return nullptr;
	}
};
```

We use it like so:

```cpp
UCLASS()
class SIMPLELOCOMOTION_API USimpleSets : public UBlueprintFunctionLibrary
{
	GENERATED_BODY()

UFUNCTION(BlueprintPure, Category=SimpleLocomotion, meta=(BlueprintThreadSafe, Keywords="Get,Getter", GameplayTagFilter="Simple.State,Simple.Stance"))
	static UAnimSequence* SimpleStateToStanceSet(const FSimpleStateToStanceSet& Set, FGameplayTag State, FGameplayTag Stance)
	{
		const auto* StanceSet = FSimpleGetter::GetSet<FSimpleStanceSet>(State, Set.Sets, Set.Fallbacks, ESetType::AnimState);
		return FSimpleGetter::GetAnim(Stance, StanceSet->Animations, StanceSet->Fallbacks);
	}
};
```

You may have noticed we return references to structs and pointers to animations, so we never copy anything. This requires that maintain a `DummySet` it can return if there is no valid entry.

```cpp
UPROPERTY()  // Allows the use of reference in getter to avoid copying structs because blueprint cannot use ptr
FSimpleTransitionSet DummySet;
```