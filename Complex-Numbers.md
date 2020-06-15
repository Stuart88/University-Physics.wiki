# The ComplexNumber Class

Source: [ComplexNumber.cs](https://github.com/Stuart88/University-Physics/blob/master/University%20Physics/Maths/ComplexNumber.cs)

namespace: `UniversityPhysics.Maths`

***

- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)
  - [Get Conjugate](#getconjugate)
  - [Conjugate](#conjugate)
- [Overrides](#overrides)
  - [ToString](#tostring)
- [Operators](#operators)
  - [Addition ( + )](#addition-operator--)
  - [Subtraction ( - )](#subtraction-operator---)
  - [Multiplication ( * )](#multiplication-operator--)
  - [Division ( / )](#division-operator--)
  - [Equal ( == )](#equal-operator--)
  - [Not Equal ( != )](#not-equal-operator--)

## Properties

```c#
public double Magnitude { get; }
public double Phase { get; }
public double RealPart { get; set; }
public double ImaginaryPart { get; set; }
```

## Constructors

```c#
ComplexNumber()

ComplexNumber(double realPart, double imagPart)
```

## Methods

### GetConjugate() 

```c# 
ComplexNumber GetConjugate()
```

Returns the conjugate of this complex number

returns: `ComplexNumber`
```c#
ComplexNumber A = new ComplexNumber(5, 1);

ComplexNumber conjugateA = A.GetConjugate();

// ===> conjugateA = "5-1i"
```

### Conjugate()

```c# 
void Conjugate()
```

Conjugates the current complex number

returns: `void`
```c#
ComplexNumber A = new ComplexNumber(5, 1);

A.Conjugate();

// ===> A = "5-1i"
```

## Overrides

### ToString()

Returns a string representation of the complex number

returns: `string`
```c#
ComplexNumber A = new ComplexNumber(5, 1);

string  s = A.ToString();

// ===> s = "5+1i"
```

## Operators

### Addition `operator + `
Addition of two complex numbers

returns: `ComplexNumber`

```c#
ComplexNumber A = new ComplexNumber(5, 1);
ComplexNumber B = new ComplexNumber(2, 3);

ComplexNumber result = A + B;

// result = Complex Number 7+4i;

```

You can also add double and int values with a complex number

```c#
ComplexNumber A = new ComplexNumber(5, 1);

ComplexNumber result = 5 + A + 2;

// result = Complex Number 12+1i;

```

### Subtraction `operator - `
Mathematical subtraction of two complex numbers

```c#
ComplexNumber A = new ComplexNumber(5, 1);
ComplexNumber B = new ComplexNumber(2, 3);

ComplexNumber result = A - B;

// result = Complex Number 3-2i;

```

You can also subtract double and int values with a complex number

```c#
ComplexNumber A = new ComplexNumber(5, 1);

ComplexNumber result = 5 - A - 2;

// result = Complex Number -2+1i;

```

### Multiplication `operator * `

Multiplies a complex number by a given numerical value

returns: `ComplexNumber`

```c#
ComplexNumber A = new ComplexNumber(5, 1);
ComplexNumber B = new ComplexNumber(2, 3);

ComplexNumber result = A * B;

// result = Complex Number 7+17i;

```

You can also multiply double and int values with a complex number

```c#
ComplexNumber A = new ComplexNumber(5, 1);

ComplexNumber result = 5.0 * A * 2;

// result = Complex Number 50+10i;

```

### Division `operator / `

Divides a complex number by a given numerical value

returns: `ComplexNumber`

```c#
ComplexNumber A = new ComplexNumber(5, 1);
ComplexNumber B = new ComplexNumber(2, 3);

ComplexNumber result = A / B;

// result = Complex Number 1-1i;

```

You can also divide double and int values with a complex number

```c#
ComplexNumber A = new ComplexNumber(5, 1);

ComplexNumber result = 1.0 / A / 2;

// result = Complex Number 0.096 - 0.019i;

```

### Equal `operator == `
Tests for equality between two complex number

returns: `bool`

```c#
ComplexNumber A = new ComplexNumber(5, 1);
ComplexNumber B = new ComplexNumber(2, 3);

bool result = A == B;

// result = False;

```

### Not Equal `operator != `

Tests for numerical inequality between two complex numbers

returns: `bool`

```c#
ComplexNumber A = new ComplexNumber(5, 1);
ComplexNumber B = new ComplexNumber(2, 3);

bool result = A != B;

// result = True;

```