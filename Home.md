# Instruction

### Download plugin from Unreal Engine Marketplace.

[https://www.unrealengine.com/marketplace/en-US/product/379318dddcd6486aa26fc771df8c4b9a](https://www.unrealengine.com/marketplace/en-US/product/379318dddcd6486aa26fc771df8c4b9a)

### Enable plugin for your project.

1. In the engine menu select: `Edit -> Plugins`.
2. Search plugin by name `Shapes Visualizer`:
![Plugins](https://user-images.githubusercontent.com/946135/192133481-2d478b36-65ad-4802-89c9-807ed97b0d86.png)
3. Enable it and restart the engine.

### Working with plugin.

1. Find and add component `Shapes Visualizer` to your actor.
2. Select shape and set its dimensions.
3. Set preffered appearance for this shape.
4. Select visibility setting.

### Some technical information.

This component does not start any ticks. And it also does not affect physics, collisions and navigation. The component does not cast shadows.

```cpp
UShapesVisualizerComponent::UShapesVisualizerComponent(const FObjectInitializer& ObjectInitializer)
    : Super(ObjectInitializer)
{
    // Tick
    PrimaryComponentTick.bCanEverTick = false;
    PrimaryComponentTick.bStartWithTickEnabled = false;

    // Collision & Navigation
    SetCollisionProfileName(UCollisionProfile::NoCollision_ProfileName);
    SetGenerateOverlapEvents(false);
    CanCharacterStepUpOn = ECB_No;
    SetCanEverAffectNavigation(false);

    // Rendering
    SetHiddenInGame(true);
    SetCastShadow(false);
    SetReceivesDecals(false);
}
```