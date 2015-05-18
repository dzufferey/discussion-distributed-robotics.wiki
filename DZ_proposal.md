#(Damien Zufferey) PL and distributed algorithm perspective.

The problem of coordinating a task is not unique to robots, so a good solution should also works in other fields and conversely we should be able to borrow ideas from other fields.
What makes the problem of robots unique:
- complexity of the environment and the tasks
- networking layer: mesh networking, mobile ad hoc network (this should be hidden from the majority of the users).


# Why distributed systems / coordination are hard:
- trying to achieve a **global goal** with participants having only **partial (local) view** of the system.
- **Communication bottleneck**: CPU ≫ bandwidth ≫ latency. So implementing a global shared _mutable_ state abstraction is not possible in general.
- **Error handling**:
    Ideally you don't want your robots all stop because one of them failed.
    Handling error properly is already hard within a single program where we have decent programming language support to handle errors, i.e., exceptions.
    However, there is no good abstraction for handling error in distributed applications (IMO).
    

# Proposed approach:
Let's assume that every robot is deterministic. If everybody share the same global view of the system, then for a single robot it is easy to decide what to do (and know what the others are doing).

Conceptually, the global view is the shared information that the robot needs to accomplish their task.
The global view is not limited to the physical world, but can also include some elements of the internal state.

I'm not claiming to cover everything, but this should at least apply to a reasonably large number of applications.

## Subdividing the problem

In this view, the problem can be decomposed into the following parts:

1. determining what should go in the global view (ideally it should be small for performance reasons)

2. implementing what the robots should (locally) do given the global view

3. determining the policy for maintaining a synchronized and coherent global view

About parts 1 and 2, in this paradigm, that should be the "easy" parts.
But they are very application specific.
So not much code reuse there, each application needs to implement these parts.

Part 3 is the technically hard part.
However, this can be generic and many systems should be able to reuse the same synchronization policy.
This is the part that we try to simplify with [PSync](https://github.com/dzufferey/round).

### Example: playing soccer.
1. The global view may contains:
    - approximate position and velocity of the ball
    - approximate positions and velocities of the players

2. The strategy to play according to which role you have

3. The synchronization should be a variation of the ε-agreement problem to weight information according to distance, e.g., the closer from the ball the most influence the local view has on the global view.
We probably need to come up with a new _soccer-agreement_ algorithm.

### Limitations

Writing algorithms in the 3rd part is pretty hard.
Therefore, PSync has a programming model designed for this purpose.
So it is not bare metal and sits above the network.
On the OSI model we are roughly providing layers 5 and 6.
Mesh networking and mobile ad hoc network is something that we can build on if it provides basic IP features, e.g., routing for point-to-point messages.
If a more precise control is required, then our model is too abstract and not directly applicable.

Unfortunately, there is no silver bullet...