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
`m1` remains unaffected by this call.

***

`csMatrix` also provides the reverse versions of the above methods, where the first `Matrix` is transposed.

## MultiplyTransposeBy(Matrix)
This multiplies the transpose of a `Matrix` instance by a second `Matrix`. In the following example, `m1` is updated to reflect the multiplication, but `m2` remains unaffected.

```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = new Matrix(new double[,] { { 7.0, 8.0, 9.0 }, { 10.0, 11.0, 12.0 } });

m1.MultiplyTransposeBy(m2);
Console.WriteLine(m1);

// OUTPUT:
// 47.00 52.00 57.00
// 64.00 71.00 78.00
// 81.00 90.00 99.00
```

The static equivalent of the above is:
```C#
Matrix m3 = Matrix.MultiplyTransposeBy(m1, m2);
```
Both `m1` and `m2` remain unaffected by this call.

## MultiplyOwnTransposeBy()
A special case of the above is multiplying the transpose of a `Matrix` by its untransposed self. `csMatrix` provides a `MultiplyOwnTransposeBy()` method to handle this:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
m1.MultiplyOwnTransposeBy();
Console.WriteLine(m1);

// OUTPUT:
// 17.00 22.00 27.00
// 22.00 29.00 36.00
// 27.00 36.00 45.00
```
The static version is:
```C#
Matrix m2 = Matrix.MultiplyOwnTransposeBy(m1);
```
`m1` remains unaffected by this call.