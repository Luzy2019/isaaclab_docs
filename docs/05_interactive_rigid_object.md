# Interacting with a rigid object

**In the previous tutorials**, we learned the essential workings of the standalone script and how to spawn different objects (or prims) into the simulation.


This tutorial shows how to `create` and `interact` with a `rigid object`. For this, we will use the `assets.RigidObject` class provided in Isaac Lab.
> 本教程将演示如何**创建**刚体对象并与之**交互**。为此，我们将使用 Isaac Lab 中提供的 `assets.RigidObject` 类。


## Code
In this script, we split the `main function` into `two separate functions`, which highlight the two main steps of setting up any simulation in the simulator:

1. Design scene: 
As the name suggests, this part is responsible for `adding all the prims` to the scene.

2. Run simulation: 
This part is responsible for `stepping the simulator`, `interacting with the prims` in the scene, e.g., changing their poses, and applying any commands to them.

A distinction between these two steps is necessary because the second step only happens after the first step is complete and the simulator is reset. Once the simulator is reset (which automatically plays the simulation), no new (physics-enabled) prims should be added to the scene as it may lead to unexpected behaviors. However, the prims can be interacted with through their respective handles.