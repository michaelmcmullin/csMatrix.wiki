`csMatrix` provides several methods that allow arbitrary operations to be applied to a `Matrix`. These are available as both instance methods (to mutate a given instance) and static methods (which leave the original instances untouched).

## ElementOperation(Func<double, double>)
This is the most straightforward method. Each element is individually manipulated according to the supplied function. In the following example, a `Matrix` is provided with a list of numbers each representing a radius. A second `Matrix`, `areas`, copies these values, then applies an operation to change each element into a list of circle areas.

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