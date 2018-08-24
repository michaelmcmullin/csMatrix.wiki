Most binary arithmetic operations have a few available forms (assume `m1` and `m2` are existing `Matrix` instances, `d` is a `double` value, `op` is an operator and `Op` is a method):
```C#
static Matrix m1 op m2;  // Returns result of m1 op m2 as a new Matrix (e.g. m1 + m2).
static Matrix m1 op d;   // Returns result of d operating on each element of m1 as a new Matrix.

Matrix m1.Op(m2); // Updates the value of m1 operated on by m2. Returns m1 to allow chaining.
Matrix m1.Op(d);  // Updates the value of m1, each element operated on by d. Returns m1.

static Matrix Op(m1, m2); // Equivalent of m1 op m2.
static Matrix Op(m1, d);  // Equivalent of m1 op d.
```
Operations between two `Matrix` instances require each instance to have the correct dimensions, otherwise an `InvalidMatrixDimensionsException` will be thrown. Details in each example below.
## Examples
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
### Subtraction
```C#
...coming soon
```
### Multiplication
```C#
...coming soon
```
### Division
```C#
...coming soon
```
