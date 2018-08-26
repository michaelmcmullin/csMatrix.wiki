Technically, you can't divide one `Matrix` by another. `csMatrix` does support dividing a `Matrix` by a `double` however. This simply divides each element by the given `double` value.

### Example
```C#
Matrix m1 = new Matrix(new double[,] {{1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}});
double val = 2.0;

Matrix result = m1 / val;
Console.WriteLine(result);
// OUTPUT:
// 0.50 1.00 1.50
// 2.00 2.50 3.00
```
Mutating a `Matrix` using division requires the `Divide` instance method. The following code will output the same result as the example above, but `m1` will be updated with the new values.
```C#
m1.Divide(val);
Console.WriteLine(m1);
```
The static `Matrix.Divide(Matrix, double)` method is the same as using the division operator (/). In fact, the operator calls the static method under the hood. For completeness, it works as follows:
```C#
Matrix result = Matrix.Divide(m1, val);
Console.WriteLine(result);
```