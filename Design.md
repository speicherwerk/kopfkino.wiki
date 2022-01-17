# The Design of kopfkino

Kopfkino is a 2d game engine built using mostly vanilla java. This ensures ease of use and maximum portability and among desktops but comes at the cost of peak performance.

The fundamental design is a best-of-all mixture between pure OOP and ECS, as outlined by the component chart below:

- The `Game` singleton stores resolution etc. and points to a current `Scene`
- A `Scene` contains a `Camera`, a Physics System and a List of `Entity`s
- An `Entity` has a `BoundingBox`, a `RenderComponent`, a `Hitbox`, a `Rigidbody` and some other properties as well as a List of `EntityComponent`s
- `Entitycomponent`s encapsulate and blueprint common behaviour that is reusable among all `Entity`s

## The loops and their order

Kopfkino has three threads running at any time, as listed below.

1. The `RenderLoop`: Renders and updated the current `Scene`
    1. For every `Entity`, follow these steps in order:
     1. call `Entity#updateBefore`
     2. call `Entity#renderBefore`
     3. call `Entity#renderer#render`
     4. For every `EntityComponent`, follow these steps, in order:
         1. call `EntityComponent#renderAfter`
         2. call `EntityComponent#updateAfter`
     5. call `Entity#renderAfter`
     6. call `Entity#updateAfter`
2. The `FixedUpdateLoop`: Updates the current `Scene` at an independent, fixed rate
    1. For every `Entity`, follow these steps in order:
        1. call `Entity#fixedUpdate`
        2. For every `EntityComponent`, follow these steps in order:
            1. call `EntityComponent#fixedUpdate`
    2. call `World#update` for the current `Scene`'s physics simulation
3. The `CollisionLoop`: Checks the current `Scene` for collisions
    1. For every `Entity` `a`, check if every other `Entity` `b` collides. If they do, follow these steps in order:
        1. update `Entity#intersectingEntites` accordingly
        2. update `Entity#blockedDirections` accordingly
        3. call `collisionStart` of `a`, its `EntityComponents`, `b` and its `EntityComponent`, in order, if applicable
        4. call `collision` of `a`, its `EntityComponents`, `b` and its `EntityComponent`, in order
    2. If they don't collide, call `collisionEnd` of `a`, its `EntityComponents`, `b` and its `EntityComponent`, in order, if applicable
