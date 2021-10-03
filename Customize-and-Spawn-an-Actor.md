## Class-based Customization

To customize an actor, one way is to create new actor class that inherts `ActorBehavior`. The new actor class can override the following functions:

```c++
// Define a set of message handlers to process different kinds of incoming messages.
zaf::MessageHandlers behavior();
// Initialize the actor after the actor is constructed.
void start();
// Clean up the actor before the actor is destroyed.
void stop();
```

To define a `MessageHandlers`, we need to pass a list of `Code - MessageHandler` mappings. The code of each message handler must be different. A message will be processed by the mesasge handler that shares the same code, where the argument types of the message handler must match with the element types of the messages, i.e., argument type using `auto` is not allowed and no type conversion on the message elements will happen. The message handler can be a lambda, a functor or a function pointer. Here is an example:

```c++
struct NewActor : public zaf::ActorBehavior {
  static constexpr zaf::Code Plus{0};
  static constexpr zaf::Code Minus{1};
  zaf::MessageHandlers behavior() override {
    return {
      Plus  - [&](int a, int b) { this->reply(Plus,  a + b); },
      Minus - [&](int a, int b) { this->reply(Minus, a - b); }
      // Wrong: `auto` is not allowed in the argument types of the message handler
      // Minus - [&](auto a, auto b) { this->reply(Minus, a - b); },
    }
  }
};
```

To spawn an actor, we pass the actor class to `ActorSystem::spawn`:
```c++
// 1. create an actor system
zaf::ActorSystem sys;
// 2. spawn the new actor
zaf::Actor new_actor = sys.spawn<NewActor>();
```

That `ActorSystem::spawn` creates an object of `NewActor` and also creates a thread that executes `ActorBehavior::launch()` with the actor object, which is basically to wait for any incoming message and pass the messages to the `MessageHandlers` defined in `behavior()`. The return value of `ActorSystem::spawn`, i.e., `zaf::Actor new_actor`, is used to send messages to the this new actor.