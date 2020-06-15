# Particle

#### Particle is derived from the [PhysicsObjectBase](https://github.com/Stuart88/University-Physics/wiki/Physics-Object-Base) class.

Source: [Particle.cs](https://github.com/Stuart88/University-Physics/blob/master/University%20Physics/PhysicsObjects/Particle.cs)

namespace: `UniversityPhysics.PhysicsObjects`

***

- [Constructors](#constructors)

## Constructors

```c#
Particle(double mass)

Particle(Vector position, double mass)
```

**Exceptions**

Particle mass must be a positive real value
```c#
if (mass <= 0)
   throw new Exception("This object cannot be massless!");
```