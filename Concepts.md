### ActorSystem, ActorEngine and ActorGroup

Both `ActorSystem` and `ActorEngine` are subclasses of `ActorGroup`, which is an abstraction of a group of actors. They are used to spawn actors, i.e., create actor objects and get them running. 

The difference between `ActorSystem` and `ActorEngine` is that `ActorSystem` runs each actor with a separated thread (i.e., more actors, more threads) and `ActorEngine` runs managed actors with a set of threads (i.e., the number of threads are fixed if you want to restrict the computing resources for running the actors).

Each `ActorSystem` contains one `zmq::context` that is used to create zmq sockets, e.g., ROUTER for in-memory communication and PUSH/PULL for network communication.

### NetGate

`NetGate` is design for message delivery among different `ActorSystem`s.

`NetGate` is independent from `ActorSystem`. Different implementations of `NetGate` are possible and allowed. Multiple `NetGate`s can be used simutaneously with one `ActorSystem`.

The current implementation of `NetGate` creates a pair of PUSH/PULL sockets when communicating with another `NetGate`.
For sending messages, local actors send messages to the Sender of `NetGate`, then the Sender forwards the messages to the Receiver of peer `NetGate`, and the Receiver finally forwards the messages to the receiver actors, as shown in the figure below.

```
+ ActorSystem A ---------------- +              + ActorSystem B ---------------- +
|                                |              |                                |
|                    + NetGate ----- +     + NetGate ------- +                   |
|                    |               |     |                 |                   |
|    Actor X ------- + --> Sender -- + --- + --> Receiver -- + ------> Actor Y   |
|                    |               |     |                 |                   |
|                    + ------------- +     + --------------- +                   |
|                                |              |                                |
+ ------------------------------ +              + ------------------------------ +
```

Message serialization/deseiralization is done inside the sender/receiver actor, instead of the Sender/Receiver of `NetGate`.

### Actor and ActorInfo

`Actor` is a handle used to send messages to an actor object. An `Actor` may refer to a local actor object, or a remote actor object in another `ActorSystem`. `Actor` is lightweight so as to make is cheap to copy and store `Actor`s.

For local actor object, `Actor` stores only the actor id. That means, for local in-memory message passing, we only need to know the id of the receiver actor object.

For remote actor object,  `Actor` needs the receiver actor id and the actor id of the Sender in the NetGate.

`Actor` can be delivered by messages with the same `ActorSystem`, e.g., `Actor a` sends `Actor b` to `Actor c` such that `c` knows about `b` and `c` can send messages to `b`.

To deliver `Actor` from one `ActorSystem` to another, we need to convert `Actor` to `ActorInfo` before delivery and convert `ActorInfo` to `Actor` after delivery. `ActorInfo` stores the id of the actor and the url of the NetGate that can be used to communicate with the actor.

### ActorBehavior and ThreadBasedActorBehavior

### Message, MessageHandler and MessageHandlers

### ScopedActor