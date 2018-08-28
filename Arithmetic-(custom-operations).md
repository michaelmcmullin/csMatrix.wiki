`csMatrix` provides several methods that allow arbitrary operations to be applied to a `Matrix`. These are available as both instance methods (to mutate a given instance) and static methods (which leave the original instances untouched).

### ElementOperation(Func<double, double>)
This is the most straightforward method. Each element is individually manipulated according to the supplied function. In the following example, a `Matrix` is provided with a list of numbers, each representing a radius. A second `Matrix`, `areas`, copies these values, then applies an operation to change each element into a list of circle areas.

The example then demonstrates the static version of this method, which also takes a `Matrix` parameter, to calculate circumferences.

```C#
Matrix radii = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix areas = new Matrix(radii);
areas.ElementOperation(r => Math.PI * r * r);
Matrix circumference = Matrix.ElementOperation(radii, r => 2 * Math.PI * r);

Console.WriteLine(areas);
Console.WriteLine(circumference);

// OUTPUT:
// 3.14 12.57 28.27
// 50.27 78.54 113.10
//
// 6.28 12.57 18.85
// 25.13 31.42 37.70
```

### ElementOperation(double, Func<double, double, double>)
A variation allows an additional `double` parameter to be used as part of each operation. For example:

```C#
Matrix m = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
double val = 5.5;
Matrix test1 = new Matrix(m);

// In the following line, a represents a Matrix element, and b is 'val'
test1.ElementOperation(val, (a, b) => (a * b) + b);

// static version: same result, note the extra Matrix parameter 'm'
Matrix test2 = Matrix.ElementOperation(m, val, (a, b) => (a * b) + b);

Console.WriteLine(test1);

// OUTPUT:
// 11.00 16.50 22.00
// 27.50 33.00 38.50
```

### ElementOperation(Matrix, Func<double, double, double>)
This version allows each element in one `Matrix` to be operated on by each element in a second `Matrix`. Obviously, both instances need to have the same dimensions. For example:

```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = new Matrix(new double[,] { { 0.1, 0.2, 0.3 }, { 0.4, 0.5, 0.6 } });

Matrix test1 = new Matrix(m1);

// 'a' is an element from test1; 'b' is a corresponding element from m2
test1.ElementOperation(m2, (a, b) => a + b);

// Same result, static version.
Matrix test2 = Matrix.ElementOperation(m1, m2, (a, b) => a + b);

Console.WriteLine(test1);

// OUTPUT:
// 1.10 2.20 3.30
// 4.40 5.50 6.60
```

## Other Uses
Note that the `ElementOperation` methods are not restricted to arithmetic operations. Anything that can be expressed as a suitable function will work. For example, to get the `Sin` of each element in a `Matrix`:

```C#
Matrix m = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
m.ElementOperation(a => Math.Sin(a));
Console.WriteLine(m);

// OUTPUT:
// 0.84 0.91 0.14
// -0.76 -0.96 -0.28
```