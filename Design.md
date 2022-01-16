# The Design of kopfkino

Kopfkino is a 2d game engine built using mostly vanilla java. This ensures ease of use and maximum portability and among desktops but comes at the cost of peak performance.

The fundamental design is a best-of-all mixture between pure OOP and ECS, as outlined by the component chart below:

- The `Game` singleton stores resolution etc. and points to a current `Scene`
- A `Scene` contains a `Camera`, a Physics System and a List of `Entity`s
- An `Entity` has a `BoundingBox`, a `RenderComponent`, a `Hitbox`, a `Rigidbody` and some other properties as well as a List of `EntityComponent`s
- `Entitycomponent`s encapsulate and blueprint common behaviour that is reusable among all `Entity`s
