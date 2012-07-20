Spawning a particle effect
Spawning a particle effect is relatively easy, simply obtain the particle object usign ParticleEffect.Get, and then call its Spawn method.

var particle = ParticleEffect.Get("explosions.barrel.explode");
particle.Spawn(new Vec3(0, 0, 100));
The code above will spawn the "explosions.barrel.explode" particle at position 0, 0, 100.