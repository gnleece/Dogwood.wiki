* OnCreate()
* OnStart()
* Update()
* OnActivate()
* OnDeactivate()
* OnDestroy()

When a gameobject is created (at scene load), it is added to the Create queue, and then OnCreate() will be called on the first frame (regardless of whether the object is active or not). This will call OnCreate() for all components on the object (regardless of whether they are enabled or not).

The object is then moved from the Create queue to the Start queue. On the next frame, OnStart() will be called on each object (regardless of whether the object is active or not). This will call OnStart() for all components on the object (regardless of whether they are enabled or not).

Then, if the object is active, it is moved to the list of Active objects, and will have Update() called each frame (which calls Update() on each component that is enabled).
