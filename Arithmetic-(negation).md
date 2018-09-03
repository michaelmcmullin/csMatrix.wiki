`csMatrix` supports the unary `-` operator, and its method equivalent `Negate()`. This has the effect of converting every element in a `Matrix` to its negative:
```C#
Matrix m1 = new Matrix(new double[,] {
                      { 1.0, 2.0, 3.0 },
                      { 4.0, 5.0, 6.0 },
                      { 7.0, 8.0, 9.0 } });
Console.WriteLine(-m1); // or Console.WriteLine(m1.Negate());

// OUTPUT:
// -1.00 -2.00 -3.00 
// -4.00 -5.00 -6.00 
// -7.00 -8.00 -9.00 
```
The static version accepts a `Matrix` as a parameter, and creates a new `Matrix` without affecting the original. The following produces the same output as before, but leaves `m1` unchanged:
```C#
// ...
Matrix m2 = Matrix.Negate(m1);
Console.WriteLine(m2);
```