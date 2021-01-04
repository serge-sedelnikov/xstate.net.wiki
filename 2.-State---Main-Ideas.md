Each state of the state machine is an atomic execution context. In real life each state is not aware of any other state. However they can share data layer, for example, to react on any changes in the "outside world" of the state.

Hence, in this framework there is no strong bundling between states. Each state can only trigger a transition to another state by ID. States are loosely bound. 

```cSharp
// defining states, each state needs an ID - given as an argument in the constructor.
// each ID need to be unique within state machine scope
State initializing = new State("initializing");

// define transitions, on what event what state to shift to
// each event is a string, as well as next state is targeted by ID
// if no state with this ID found, the exception is thrown
initializing
.WithTransition("INITIALIZATION_DONE", "waitingForUser")
.WithTransition("INITIALIZATION_ERROR", "reportingError");
```

Each state has so called **services** to invoke, services affects state machine flow, service can cause state machine to switch state. Each state can have one or multiple services, that are executed in parallel, and raice for the first service to trigger event or finalized, causing all other services to be cancelled.

Service can be also another state machine - this helps to make complicated code cleaner.

As side effect, each state also can invoke **actions on enter** and **actions on exit**, as well as **activity** - a long running background operation that can't affect state machine. (see next chapters for details)