# Vectors

- [Properties](https://github.com/Stuart88/University-Physics/wiki/Vectors/#properties)
- [Constructors](https://github.com/Stuart88/University-Physics/wiki/Vectors/#constructors)
  - [Default](#default)
  - 2D Vector
  - 3D Vector

## Properties
```c#
double X { get; set; }
double Y { get; set; }
double Z { get; set; }
```

## Constructors


### Default
Creates new vector positioned at origin (0, 0, 0)
```c#
Vector v1 = new Vector(); 

// ===> (0, 0, 0)
```

### 2D Vector
Creates a new vector taking X and Y values as parameters
```c#
Vector v2 = new Vector(12, 100.45); 

// v2 ===> (12, 100.45, 0)
```

### 3D Vector
Creates a new vector taking X, Y and Z values as parameters
```c#
Vector v3 = new Vector(12, 100.45 0.6);

// ===> (12, 100.45, 0.6)
```

## Methods

### Dot 