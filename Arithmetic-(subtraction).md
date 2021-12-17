### Setup
For each example below, assume the following values are already defined:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = new Matrix(new double[,] { { 6.0, 5.0, 4.0 }, { 3.0, 2.0, 1.0 } });
Matrix m3 = new Matrix(new double[,] { { 1.0, 2.0 }, { 3.0, 4.0 }, { 5.0, 6.0 } });
double val = 3.5;
```
### Subtraction
Subtracting one `Matrix` instance from another requires that both objects have the same dimensions. 
```C#
Matrix result = m1 - m2;
// Matrix error = m1 - m3; // Throws InvalidMatrixDimensionsException
Console.WriteLine(result);

// Output:
// -5.00 -3.00 -1.00
// 1.00 3.00 5.00
```
Subtracting a `double` from a `Matrix` subtracts the value from each element within the `Matrix`.
```C#
Matrix result = m2 - val;
Console.WriteLine(result);

// Output:
// 2.50 1.50 0.50
// -0.50 -1.50 -2.50
```
Subtracting a `Matrix` from a `double` subtracts each element within the `Matrix` from the value.
```C#
Matrix result = val - m2;
Console.WriteLine(result);

// Output:
// -2.50 -1.50 -0.50
// 0.50 1.50 2.50
```

Mutating a `Matrix` using subtraction requires the `Subtract` instance method. The following code will output the same result as the examples above, but `m1` and `m2` will be updated with the new values.
```C#
m1.Subtract(m2);
m2.Subtract(val);
// m1.Subtract(m3); // Throws InvalidMatrixDimensionsException 

Console.WriteLine(m1);
Console.WriteLine(m2);
```
The static `Matrix.Subtract(Matrix, Matrix)` and  `Matrix.Subtract(Matrix, double)` methods are the same as using the subtraction operator (-). In fact, the operator calls the static method under the hood. For completeness, it works as follows:
```C#
Matrix result1 = Matrix.Subtract(m1, m2);
Matrix result2 = Matrix.Subtract(m2, val);
// Matrix error = Matrix.Subtract(m1, m3); // Throws InvalidMatrixDimensionsException

Console.WriteLine(result1);
Console.WriteLine(result2);
```