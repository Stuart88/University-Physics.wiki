# Gravitational Body

Source: [GravitationalBody.cs](https://github.com/Stuart88/University-Physics/blob/master/University%20Physics/PhysicsObjects/GravitationalBody.cs)

namespace: `UniversityPhysics.PhysicsObjects`


***


GravitationalBody is derived from the [PhysicsObjectBase](https://github.com/Stuart88/University-Physics/wiki/Physics-Object-Base) class.

- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)
  - [GravitationalForceOn](#gravitationalforceon)
  - [OrbitPeriodAtDistance](#orbitperiodatdistance)

## Properties
```c#
double Radius { get; set; }
double EscapeVelocity { get; }
double GravityAtSurface { get; }
```

## Constructors
```c#
//All gravitational bodies must have mass and radius.

GravitationalBody(double radius, double mass)
```

## Methods

### GravitationalForceOn() 

```c# 
Vector GravitationalForceOn(GravitationalBody b)
```

Calculates the gravitational force that exists between this body and another gravitational body.

Returns Force (Vector) directed toward this body, i.e. if the other body has higher gravitational strength, the force will be negative (directed away from this body)

returns: `Vector`
```c#
//Create Earth object. Position: (0, 0, 0)
GravitationalBody earth = CommonAstroObjects.Earth;

//Human mass: 85kg
GravitationalBody human = TestObjects.Human;

//Place human 1 metre above earth's surface
human.Position = new Vector(AstrophysicalConstants.Earth_Radius + 1, 0, 0);

//Calculate gravitational force exerted by earth on human
Vector weight = earth.GravitationalForceOn(human);

// ===> weight = Vector(833.85, 0, 0) (Newtons)
```

### OrbitPeriodAtDistance() 

```c# 
double OrbitPeriodAtDistance(double orbitRadius, TimeMeasure timeMeasure = TimeMeasure.Second)
```

Finds the time to complete a full orbit about a gravitational body at a given orbit radius

Returns orbit time using desired time format, specified via `timeMeasure` parameter

returns: `double`
```c#

GravitationalBody earth = CommonAstroObjects.Earth;

double moon_DistanceFromEarth = 384399861; //metres

double moon_obritPeriod = earth.OrbitPeriodAtDistance(moonDistanceFromEarth, TimeMeasure.Day);

// ===> moon_obritPeriod = 27.32 days
```
