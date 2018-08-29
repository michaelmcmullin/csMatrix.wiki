Because multiplying one `Matrix` by the transpose of another is a common operation, `csMatrix` provides a few special-purpose methods to handle this.

## MultiplyByTranspose(Matrix)
This multiplies a `Matrix` instance by the transpose of a second `Matrix`. In the following example, `m1` is updated to reflect the multiplication, but `m2` remains unaffected.

```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = new Matrix(new double[,] { { 7.0, 8.0, 9.0 }, { 10.0, 11.0, 12.0 } });

m1.MultiplyByTranspose(m2);
Console.WriteLine(m1);

// OUTPUT:
// 50.00 68.00
// 122.00 167.00
```

The static equivalent of the above is:
```C#
Matrix m3 = Matrix.MultiplyByTranspose(m1, m2);
```
Both `m1` and `m2` remain unaffected by this call.

## MultiplyByOwnTranspose()
A special case of the above is multiplying a `Matrix` by the transpose of itself. `csMatrix` provides a `MultiplyByOwnTranspose()` method to handle this:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
m1.MultiplyByOwnTranspose();
Console.WriteLine(m1);

// OUTPUT:
// 14.00 32.00
// 32.00 77.00
```
The static version is:
```C#
Matrix m2 = Matrix.MultiplyByOwnTranspose(m1);
```