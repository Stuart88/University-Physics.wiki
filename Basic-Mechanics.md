# Basic Mechanics

#### Basic Mechanics provides a set of extension methods for basic mechanics calculations

Source: [BasicMechanics.cs](https://github.com/Stuart88/University-Physics/blob/master/University%20Physics/Mechanics/BasicMechanics.cs)

namespace: `UniversityPhysics.Mechanics`

***

- [Methods](#methods)
 - [Centre Of Mass](#centreofmass)
   - [As Extension Method](#as-extension-method)
   - [As Static Method](#as-static-method)

## Methods

### CentreOfMass() 

```c# 
Vector CentreOfMass(this PhysicsObjectBase[] objects)

Vector CentreOfMass<T>(this List<T> p) where T : PhysicsObjectBase
```

Finds the centre of mass of an set of Physics objects

returns: `Vector`

CentreOfMass can be used with any Array or List of objects that inherit from [PhysicsObjectBase](https://github.com/Stuart88/University-Physics/wiki/Physics-Object-Base)

```c#

// Array of PhysicsObjects

Particle[] P_Array = new Particle[]
{
    new Particle(new Vector(0,0,0), mass: 1),
    new Particle(new Vector(0,1,0), mass: 1),
    new Particle(new Vector(1,1,0), mass: 1),
    new Particle(new Vector(1,0,0), mass: 1),
};

// List of PhysicsObjects

List<Particle> P_List = new List<Particle>()
{
    new Particle(new Vector(0,0,0), mass: 1),
    new Particle(new Vector(0,1,0), mass: 1),
    new Particle(new Vector(1,1,0), mass: 1),
    new Particle(new Vector(1,0,0), mass: 1),
};
```
#### As Extension Method
```c#

Vector centrePoint = P_Array.CentreOfMass();
Vector centrePoint2 = P_List.CentreOfMass();

// ===> centrePoint  = Vector(0.5, 0.5, 0)
// ===> centrePoint2 = Vector(0.5, 0.5, 0)
```

#### As Static Method
```c#

Vector centrePoint = BasicMechanics.CentreOfMass(P_Array);
Vector centrePoint2 = BasicMechanics.CentreOfMass(P_List);

// ===> centrePoint  = Vector(0.5, 0.5, 0)
// ===> centrePoint2 = Vector(0.5, 0.5, 0)
```

