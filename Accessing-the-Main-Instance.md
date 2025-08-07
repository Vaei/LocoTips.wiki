# <img align="right" width=128, height=128 src="https://github.com/user-attachments/assets/77a83fb4-95a2-4d39-b04e-d76b14cd37b4">

> [!CAUTION]
> This specifically applies to `ThreadSafeUpdateAnimation()`
> <br>Accessing the Main Instance during `InitializeAnimation()` or `UpdateAnimation()` should use `GetOwningComponent()->GetAnimInstance()`

# Don't Do This

```cpp
UMyAnimInstance* MainAnim = GetOwningComponent()->GetAnimInstance()
```

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/4b8c4396-e3e7-42e8-98d6-0c3ee6118131" />

# Do This

```cpp
UAnimInstance* AnimInstance = GetProxyOnAnyThread<FAnimInstanceProxy>().GetSkelMeshComponent()->GetAnimInstance();
UMyAnimInstance* MyAnimInstance = CastChecked<UMyAnimInstance>(AnimInstance);
```

<img style="height: auto; max-width: 100%;" alt="image" src="https://github.com/user-attachments/assets/e8a19bd2-24a9-49eb-acba-2ea64ac779c1" />

> [!NOTE]
> Property bindings that use the `Property Access` node are fast and thread-safe

> [!WARNING]
> You may need to null check - This was kept simple and to the point