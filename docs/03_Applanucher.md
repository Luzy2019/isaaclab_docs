1. we will demonstrate how to use AppLauncher to enable livestreaming 
2. configure the isaacsim.simulation_app.SimulationApp instance it wraps, while also allowing user-provided options.


The AppLauncher is a wrapper for SimulationApp to simplify its configuration



Applauncher是simulationApp的封装
> 注：simulationApp, simulationContext

The AppLauncher presents an interface that can handle these extensions and startup options in a portable manner across a variety of use cases. 
To achieve this, we offer CLI and envar flags which can be merged with user-defined CLI args, while passing forward arguments intended for SimulationApp.