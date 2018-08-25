### Setup
For each example below, assume the following values are already defined:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = new Matrix(m1);
Matrix m3 = new Matrix(new double[,] { { 1.0, 2.0 }, { 3.0, 4.0 }, { 5.0, 6.0 } });
double val = 3.5;
```
### Multiply
Multiplying two `Matrix` instances requires that the number of rows in the first `Matrix` must match the number of columns in the second.
```C#
Matrix result = m1 * m3;
// Matrix error = m1 * m2; // Throws InvalidMatrixDimensionsException
Console.WriteLine(result);

// Output:
// 22.00 28.00
// 49.00 64.00
```
Multiplying a `Matrix` by a `double` multiplies each element within the `Matrix` by the value.
```C#
Matrix result = m2 * val;
Console.WriteLine(result);

// Output:
// 3.50 7.00 10.50
// 14.00 17.50 21.00
```
Mutating a `Matrix` using multiplication requires the `Multiply` instance method. The following code will output the same result as the examples above, but `m1` and `m2` will be updated with the new values.
```C#
m1.Multiply(m3);
m2.Multiply(val);
// m1.Multiply(m2); // Throws InvalidMatrixDimensionsException 

Console.WriteLine(m1);
Console.WriteLine(m2);
```
The static `Matrix.Multiply(Matrix, Matrix)` and `Matrix.Multiply(Matrix, double)` methods are the same as using the multiplication operator (*). In fact, the operator calls the static method under the hood. For completeness, it works as follows:
```C#
Matrix result1 = Matrix.Multiply(m1, m3);
Matrix result2 = Matrix.Multiply(m2, val);
// Matrix error = Matrix.Multiply(m1, m3); // Throws InvalidMatrixDimensionsException

Console.WriteLine(result1);
Console.WriteLine(result2);
```