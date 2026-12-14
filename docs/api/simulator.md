# neSimulator

## CreateSimulator, DestroySimulator

```cpp
static neSimulator * CreateSimulator(const neSimulatorSizeInfo & sizeInfo,
                                     neAllocatorAbstract * alloc = NULL,
                                     const neV3 * gravity = NULL);
static void DestroySimulator(neSimulator * sim);
```

Use `CreateSimulator` to create a new instance of the simulator.

`sizeInfo` specifies the amount of various objects to allocate within the
simulator.

`alloc` is a user-supplied memory allocator object. Supply your own allocator
object based on the `neAllocatorAbstract` class. Supplying `NULL` tells the
simulator to use the default allocator object which uses the standard `malloc`
and `free` functions.

Use `DestroySimulator` to delete an existing instance of the simulator object.

See also [`neSimulatorSizeInfo`](simulator-size-info.md), [`neAllocatorAbstract`](allocator-abstract.md).

## Creating and freeing bodies

```cpp
neRigidBody * CreateRigidBody();
neRigidBody * CreateRigidParticle();
neAnimatedBody * CreateAnimatedBody();
void FreeRigidBody(neRigidBody * body);
void FreeAnimatedBody(neAnimatedBody * body);
```

Use these functions to create or free a rigid body (`neRigidBody`), rigid
particle (`neRigidBody`), or animated body (`neAnimatedBody`).

See also [`neRigidBody`](rigid-body.md), [`neAnimatedBody`](animated-body.md).

## GetCollisionTable

```cpp
neCollisionTable * GetCollisionTable();
```

Retrieve the pointer to the collision table. A collision table specifies the
collision response between different collision groups inside the simulation.

See also [`neCollisionTable`](collision-table.md).

## SetMaterial, GetMaterial

```cpp
bool SetMaterial(s32 index, f32 friction, f32 restitution);
bool GetMaterial(s32 index, f32& friction, f32& restitution);
```

Specify and retrieve the material properties for a corresponding material index.

By default all materials have the following values:

- friction = 0.5
- restitution = 0.4

!!! note "Differs from the original documentation"
    The original HTML gives friction = 0.4 and restitution = 0.5. The values
    above are the ones set by the code.

## Advance

```cpp
void Advance(f32 sec, s32 nSteps = 1, nePerformanceReport * perfReport = NULL);
```

Advance the simulation by the amount `sec`, specified in seconds. `nSteps`
specifies the number of sub-steps to perform.

`perfReport`, if supplied, would be filled with the simulator's performance
information during this time step.

See also [`nePerformanceReport`](performance-report.md).

!!! note "Differs from the original documentation"
    The original HTML says `sec` is in milliseconds. The code and the samples
    use seconds.

## SetTerrainMesh

```cpp
void SetTerrainMesh(neTriangleMesh * tris);
```

Use this function to specify the terrain mesh to the simulator.

See also [`neTriangleMesh`](triangle-mesh.md).

## CreateJoint, FreeJoint

```cpp
neJoint * CreateJoint(neRigidBody * bodyA);
neJoint * CreateJoint(neRigidBody * bodyA, neRigidBody * bodyB);
neJoint * CreateJoint(neRigidBody * bodyA, neAnimatedBody * bodyB);
void FreeJoint(neJoint * joint);
```

Create and free a joint object. The first form of `CreateJoint` takes one
`neRigidBody`. This means the joint constrains the rigid body to the world. The
second and third forms require a joint which constrains `bodyA` to another rigid
body or to an animated body respectively.

When a rigid body or animated body is freed, all their associated joints,
geometries, sensors and callbacks are freed automatically.

See also [`neJoint`](joint.md).

## SetBreakageCallback, GetBreakageCallback

```cpp
void SetBreakageCallback(neBreakageCallback * cb);
neBreakageCallback * GetBreakageCallback();
```

Specify and retrieve the breakage callback function. The breakage callback
function is called by the simulator whenever a breakage is about to occur. The
callback function is called for each geometry object which has broken. When the
geometry is broken, a new rigid body (or rigid particle, depending on the
breakage flag) is spawned. During the breakage callback function the application
can retrieve the pointer to the newly spawned object.

See also `neBreakageCallback`.

## SetCollisionCallback, GetCollisionCallback

```cpp
void SetCollisionCallback(neCollisionCallback * cb);
neCollisionCallback * GetCollisionCallback();
```

Specify and retrieve the collision callback function. The collision callback
function returns information about a collision between two objects in the
simulation. Each pair of objects will only receive a maximum of one collision
callback for each timestep of the simulation.

See also [`neCollisionCallback`](types.md).

## SetTerrainTriangleQueryCallback, GetTerrainTriangleQueryCallback

```cpp
void SetTerrainTriangleQueryCallback(neTerrainTriangleQueryCallback * cb);
neTerrainTriangleQueryCallback * GetTerrainTriangleQueryCallback();
```

## Log output

```cpp
void SetLogOutputCallback(neLogOutputCallback * cb);
neLogOutputCallback * GetLogOutputCallback();
void SetLogOutputLevel(LOG_OUTPUT_LEVEL lvl = LOG_OUTPUT_LEVEL_FULL);
```

## GetCurrentSizeInfo, GetStartSizeInfo

```cpp
neSimulatorSizeInfo GetCurrentSizeInfo();
neSimulatorSizeInfo GetStartSizeInfo();
```

See also [`neSimulatorSizeInfo`](simulator-size-info.md).

## GetMemoryAllocated

```cpp
void GetMemoryAllocated(s32 & memoryAllocated);
```
