# Controller callbacks

## neRigidBodyControllerCallback

```cpp
virtual void RigidBodyControllerCallback(neRigidBodyController * controller) {};
```

## neJointControllerCallback

```cpp
virtual void JointControllerCallback(neJointController * controller) {};
```

!!! note "Differs from the header"
    `include/tokamak.h` declares both methods as pure virtual, with a
    `timeStep` parameter and a different name for the joint one:

    ```cpp
    virtual void RigidBodyControllerCallback(neRigidBodyController * controller, float timeStep) = 0;
    virtual void ConstraintControllerCallback(neJointController * controller, float timeStep) = 0;
    ```

    The example below also uses the old signature.

These two classes, along with neRigidBodyController and neJointController, provide the application an interface to periodically control neRigidBody and neJoint.

The following steps illustrate how to use neRigidBodyControllerCallback.

1) The application derives its own neRigidBodyControllerCallback class, with its own implementation of the RigidBodyControllerCallback method

```cpp
class MyRigidBodyControllerCallback : public neRigidBodyControllerCallback
{
public:
    virtual void RigidBodyControllerCallback(neRigidBodyController * controller)
    {
        // controller code goes here.
        controller->SetControllerForce(...);
    };
};
```

2) The application creates a neRigidBody object, and adds the controller callback to it by calling

```cpp
MyRigidBodyControllerCallback callbackInstance;
rb->AddController(&callbackInstance, 0); // period of 0 meaning once per timestep.
```

3) Periodically (in this case, once per simulation time step), the simulator object will call the callbackInstance::RigidBodyControllerCallback function.

4) To apply force and torque to the rigid body during the callback, use the parameter neRigidBodyController * controller.

See also [`neRigidBodyController`](rigid-body-controller.md), neRigidBody::AddController
