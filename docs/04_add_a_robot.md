> [https://isaac-sim.github.io/IsaacLab/main/source/tutorials/01_assets/add_new_robot.html#adding-a-new-robot-to-isaac-lab](https://isaac-sim.github.io/IsaacLab/main/source/tutorials/01_assets/add_new_robot.html#adding-a-new-robot-to-isaac-lab)


## Once the robot is imported and tuned for simulationwe 

--- 

must define those interfaces necessary to   
1. clone the robot across multiple environments,  
2. drive its joints,  
3. properly reset it,   
regardless of the chosen workflow or training framework.

Isaac Lab provides `a collection of configuration classes` that define which parts of the USD need to be cloned.


## In this tutorial, we will examine how to add a new robot to Isaac Lab

---

The key step is creating an `AssetBaseCfg`:
    a. defines the interface between the `USD articulation` of the robot and the `learning algorithms` available through Isaac Lab.

## Code

---

Fundamentally, a robot is an articulation with joint drives. 

To move a robot around in the simulation, we must 
1. apply targets to its drives
2. step the sim forward in time. 
    
However, to control a robot strictly through joint drives is **tedious**
( especially if you want to control anything complex, and doubly so if you want to clone the robot across multiple environments. )

To facilitate this, Isaac Lab provides `a collection of configuration classes`:
1. which parts of the USD need to be cloned
2. which parts are actuators to be controlled by an agent
3. how it should be reset
4. etc… 

There are many ways you can configure a single robot asset for Isaac Lab depending on how much fine tuning the asset requires. 

> 根据机器人模型需要进行的精细调优程度，在 Isaac Lab 中配置单个机器人资源的方式有很多种。

To demonstrate, the tutorial script imports two robots: 
1. The first robot, the `Jetbot`, is configured `minimally`
2. The second robot, the `Dofbot`, is configured `with additional parameters`.

## Add Jetbot
The Jetbot is a simple, two wheeled differential base with a camera on top.

The asset is used for a number of demonstrations and tutorials in Isaac Sim, so we know it’s good to go!

To bring it into Isaac lab, we must define one of these configurations. 
(Because a robot is an `articulation` with joint drives, we define an `ArticulationCfg` that describes the robot.)

- ArticulationCfg
    - spawn: `USDFileCfg ` -> `SpawnerCfg`

    - actuators: `dictionary`: `{ partName: ActuatorCfg }`
        `dictionary` of `Actuator Configs` and **defines what parts of the robot we intend to control with an agent**
        1. Isaac Lab provides a collection of actuator classes that can be used to match common actuator models 
        2. or even implement your own!

- Specifying joint name keys for this dictionary can be done to varying levels of specificity. The jetbot only has a few joints, and we are just going to use the defaults specified in the USD asset, so we can use a simple regex, .* to specify all joints. Other regex can also be used to group joints and associated configurations.
> 为该字典指定关节名称键时，可以设置**不同的精细程度**。JetBot 机器人只有少数几个关节，而我们只需直接使用 USD 资源中预设的默认配置，因此可以用简单的正则表达式 `.*` 来指代所有关节。也可以使用其他正则表达式对关节及相关配置进行分组。

- Both `stiffness` and `damping` must be specified in the implicit actuator, but a value of None will use the defaults defined in the USD asset.
> 在隐式执行器中必须同时指定**刚度**和**阻尼**，但如果将其设为 `None`，则会使用 USD 资源中定义的默认值。


### example
```python
import isaaclab.sim as sim_utils
from isaaclab.actuators import ImplicitActuatorCfg
from isaaclab.assets import AssetBaseCfg
from isaaclab.assets.articulation import ArticulationCfg
from isaaclab.scene import InteractiveScene, InteractiveSceneCfg
from isaaclab.utils.assets import ISAAC_NUCLEUS_DIR

JETBOT_CONFIG = ArticulationCfg(
    spawn=sim_utils.UsdFileCfg(usd_path=f"{ISAAC_NUCLEUS_DIR}/Robots/NVIDIA/Jetbot/jetbot.usd"),
    actuators={"wheel_acts": ImplicitActuatorCfg(joint_names_expr=[".*"], damping=None, stiffness=None)},
)
```


## Add Dofbot

The Dofbot is a hobbiest robot arm with several joints, and so we have more options available for configuration. 
The two most notable differences though is the addition of configurations for physics properties, and the initial state of the robot, init_state.
> Dofbot 是一款面向爱好者的机械臂，拥有多个关节，因此可供配置的选项也更多。不过，最显著的两处区别在于增加了**物理属性配置**以及机器人的**初始状态 init_state** 配置。

- ArticulationCfg
    - spawn: `USDFileCfg ` -> `SpawnerCfg`
        - usd_path: `String`
        - rigid_props: `RigidBodyPropertiesCfg`
        - articulation_props: `ArticulationRootPropertiesCfg`
    - actuators: `dictionary`: `{ partName: ActuatorCfg }`
        `dictionary` of `Actuator Configs` and **defines what parts of the robot we intend to control with an agent**
        1. Isaac Lab provides a collection of actuator classes that can be used to match common actuator models 
        2. or even implement your own!
    - init_state: `InitialStateCfg`
        - joint_pos
        - pos

The USDFileCfg has special parameters for `rigid bodies` and `robots`, among others. 
> USDFileCfg 针对刚体、机器人等对象提供了专用参数。

The `rigid_props` parameter expects a `RigidBodyPropertiesCfg` that allows you to specify `body link properties` of the robot being spawned relating to its behavior as a “physical object” in the simulation. 
> rigid_props 参数需要传入一个 RigidBodyPropertiesCfg，用于配置所生成机器人的连杆属性，这些属性决定了它在仿真中作为 “物理对象” 的行为表现。

The `articulation_props` meanwhile governs the properties relating to the solver being used to step the joints through time, and so it expects an `ArticulationRootPropertiesCfg` to be configured. 
> articulation_props 则控制与关节迭代求解器相关的属性，因此需要配置一个 ArticulationRootPropertiesCfg

There are many other physics properties and parameters that can be specified through configurations provided by isaaclab.sim.schemas.
> 还有许多其他物理属性与参数，可以通过 isaaclab.sim.schemas 提供的配置类进行设置。

The `ArticulationCfg` can optionally include the `init_state` parameter, that defines the initial state of the articulation. 
The initial state of an articulation is a special, user defined state that is used when the robot is spawned or reset by Isaac Lab. 
> ArticulationCfg 可以选择性地包含 init_state 参数，用于定义运动机构的初始状态。运动机构的初始状态是由用户自定义的特殊状态，会在机器人被生成或被 Isaac Lab 重置时生效。

The initial joint state, joint_pos, is specified by a `dictionary` of floats with the USD joint names as keys (not the actuator names). 
> 初始关节状态 joint_pos 以字典形式指定，键为 USD 中的关节名称（而非执行器名称），值为浮点数。

Something else worth noting here is the coordinate system of the initial position, pos, which is that of the environment. In this case, by specifying a position of (0.25, -0.25, 0.0) we are offsetting the spawn position of the robot from the origin of the environment, and not the world.

Armed with the configurations for these robots, we can now add them to the scene and interact with them in the usual way for the direct workflow: by defining an InteractiveSceneCfg containing the articulation configs for the robots …