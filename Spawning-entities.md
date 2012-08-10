`Entity.Spawn<T>(string name, Vec3 pos)`

The Entity.Spawn method can be used to spawn CryMono entities into the game world.

An example of spawning a custom entity:

`public class MyEntity : Entity {}

Entity.Spawn<MyEntity>("myEntity1", Vec3.Zero);`