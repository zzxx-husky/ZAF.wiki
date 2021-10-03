## Class-based Customization

To customize an actor, one way is to create new actor class that inherts `ActorBehavior`. The new actor class can override the following functions:

```c++
// Define a set of message handlers to process different kinds of incoming messages.
MessageHandlers behavior();
// Initialize the actor after the actor is constructed.
void start();
// Clean up the actor before the actor is destroyed.
void stop();
```

To define a `MessageHandlers`, we need to pass a list of `Code - MessageHandler` mappings. The code of each message handler must be different. A message will be processed by the mesasge handler that shares the same code, where the argument types of the message handler must match with the element types of the messages, i.e., argument type using **auto** is not allowed and no **type conversion** on the message elements will happen. The message handler can be a lambda, a functor or a function pointer. Here is an example:

```c++
struct NewActor : public ActorBehavior {
  static constexpr Code Plus{0};
  static constexpr Code Minus{1};
  MessageHandlers behavior() override {
    return {
      Plus  - [&](int a, int b) { this->reply(Plus,  a + b); },
      Minus - [&](int a, int b) { this->reply(Minus, a - b); }
    }
  }
};
```

To spawn an actor, we pass the actor class to `ActorSystem::spawn`:
```c++
// 1. create an actor system
ActorSystem actor_system;
// 2. spawn the new actor
Actor new_actor = actor_system.spawn<NewActor>();
```

That `ActorSystem::spawn` creates an object of `NewActor`. Underneath it creates a thread that executes `ActorBehavior::launch()` with the actor object, which is basically to wait for incoming messages and pass the messages to the `MessageHandlers` defined in `behavior()`. The return value of `ActorSystem::spawn`, i.e., `Actor new_actor`, is a handle used to send messages to the this new actor.

A class-based actor terminates when `ActorBehavior::deactivate()` is called, where `stop()` is called and the actor object will be destroyed.

## Lambda-based Customization
Another way to customize an actor is to describe the behavior of an actor using a lambda:

```c++
Actor new_actor = actor_system.spawn([&](ActorBehavior& self) {
  /* send or receive messages here */
});
```

A lambda-based actor terminates when the invocation of the lambda finishes.

## Spawn actors with ActorEngine

`ActorEngine` runs the actors with a set of threads, where the number of threads is independent from the number of actors. Obviously, `ActorEngine` only allows class-based actors.

```c++
// Use 4 threads
ActorEngine engine{actor_system, 4};
// Spawn a NewActor inside the engine.
Actor new_actor = engine.spawn<NewActor>();
```

Underneath, `ActorEngine` distributes the actors to the threads and each thread listens to the messages that are sent to the actors it manages. It also provides a simple load balance strategy which migrates the actors among the threads in order to make the loads of threads balance (see [example](https://github.com/zzxx-husky/ZAF/blob/master/examples/load_rebalance.cpp) here).

`ActorEngine` is only one of the choices for running actors. Users may create their own `ActorEngine` that runs actors with different strategies.