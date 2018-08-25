### Setup
For each example below, assume the following values are already defined:
```C#
Matrix m1 = new Matrix(new double[,] {{1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}});
Matrix m2 = new Matrix(m1);
Matrix m3 = new Matrix(new double[,] { { 1.0, 2.0 }, { 3.0, 4.0 }, { 5.0, 6.0 } });
double val = 3.5;
```
### Addition
Adding two `Matrix` instances requires that both objects have the same dimensions. 
```C#
Matrix result = m1 + m2;
// Matrix error = m1 + m3; // Throws InvalidMatrixDimensionsException
Console.WriteLine(result);

// Output:
// 2.00 4.00 6.00 
// 8.00 10.00 12.00 
```
Adding a `double` to a `Matrix` adds the value to each element within the `Matrix`.
```C#
Matrix result = m1 + val;
Console.WriteLine(result);

// Output:
// 4.50 5.50 6.50 
// 7.50 8.50 9.50 
```
Mutating a `Matrix` using addition requires the `Add` instance method. The following code will output the same result as the examples above, but `m1` and `m2` will be updated with the new values.
```C#
m1.Add(m2);
m2.Add(val);
// m1.Add(m3); // Throws InvalidMatrixDimensionsException 

Console.WriteLine(m1);
Console.WriteLine(m2);
```
The static `Matrix.Add(Matrix, Matrix)` and `Matrix.Add(Matrix, double)` methods are the same as using the addition operator (+) above. In fact, the operator calls the static method under the hood. For completeness, it works as follows:
```C#
Matrix result1 = Matrix.Add(m1, m2);
Matrix result2 = Matrix.Add(m1, val);
// Matrix error = Matrix.Add(m1, m3); // Throws InvalidMatrixDimensionsException

Console.WriteLine(result1);
Console.WriteLine(result2);
```