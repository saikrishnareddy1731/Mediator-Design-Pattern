# Mediator Design Pattern in Java

## Overview

The **Mediator Pattern** is a **behavioral design pattern** that reduces chaotic dependencies between objects.  
Instead of communicating directly, objects interact through a **mediator** object, making the system easier to maintain and extend.

---

## Key Points

- Promotes **loose coupling** by keeping objects from referring to each other explicitly.
- Encapsulates how objects interact in a **mediator** class.
- Makes it easy to add new participants without modifying existing ones.

---

## Real-world Analogy

Think of a **group chat application**:  
- Users don’t message each other directly.  
- Instead, they send messages to a **chat server (mediator)**.  
- The server forwards the message to other users.  

Here, the **chat server acts as the mediator**.

---

## Components

1. **Mediator Interface** → Declares communication methods.  
   Example: `ChatMediator`

2. **Concrete Mediator** → Implements communication logic and keeps track of participants.  
   Example: `ChatMediatorImpl`

3. **Colleague (Abstract User)** → Defines participant behavior.  
   Example: `User`

4. **Concrete Colleague** → Implements user actions.  
   Example: `UserImpl`

5. **Client** → Creates mediator and users, and drives communication.  
   Example: `Main`

---

## UML Diagram

```mermaid
classDiagram
    direction LR

    ChatMediator <|.. ChatMediatorImpl
    User <|-- UserImpl
    ChatMediatorImpl --> User : manages
    User --> ChatMediator : communicates
    Main --> ChatMediatorImpl
    Main --> UserImpl

    class ChatMediator {
        <<interface>>
        +sendMessage(msg, user)
        +addUser(user)
    }

    class ChatMediatorImpl {
        -List<User> users
        +sendMessage(msg, user)
        +addUser(user)
    }

    class User {
        <<abstract>>
        -ChatMediator mediator
        -String name
        +send(msg)
        +receive(msg)
    }

    class UserImpl {
        +send(msg)
        +receive(msg)
    }

    class Main {
        +main()
    }
