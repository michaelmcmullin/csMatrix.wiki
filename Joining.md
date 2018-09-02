Joining two `Matrix` instances together to form one larger `Matrix` uses the `Join(Matrix m, MatrixDimension dimension)` method. The `Matrix` parameter is straightforward: this is the `Matrix` you want to join onto your current instance.

The `MatrixDimension` parameter needs a little explaining. If both matrices are square, how should the be joined? It's possible to put them side by side, creating a `Matrix` that's twice the width. It's equally possible to place them one on top of the other. `MatrixDimension` is an `enum` with three enumerators: `Auto`, `Rows` and `Columns`.

`Rows` and `Columns` will join the matrices by adding more rows or columns respectively. `Auto` will take a guess: if both matrices have the same number of rows, it will add more columns; otherwise, it adds more rows.

If the description for `Auto` seems counterintuitive, consider the following matrices:
```
1 2 3     7 8
4 5 6     9 0
```
They have the same number of rows, but if `Auto` joined them by adding rows, you'd get this:
```
1 2 3
4 5 6
7 8
9 0
```
This isn't a valid `Matrix` because there's a gap in the bottom-right corner. By joining them by adding columns however, you get the following:
```
1 2 3 7 8
4 5 6 9 0
```
This *is* a valid `Matrix`, so it's the correct option.

To implement this in `csMatrix` would look something like this:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = new Matrix(new double[,] { { 7.0, 8.0 }, { 9.0, 0.0 } });
m1.Join(m2, MatrixDimension.Auto); // You could also use MatrixDimension.Columns
Console.WriteLine(m1);

// OUTPUT:
// 1.00 2.00 3.00 7.00 8.00
// 4.00 5.00 6.00 9.00 0.00
```
A static method is also available to leave the original matrices unchanged:
```C#
// ...
Matrix m3 = Matrix.Join(m1, m2, MatrixDimension.Auto);
Console.WriteLine(m3);
```
If you try to join two matrices with incompatible dimensions, an `InvalidMatrixDimensionsException` will be thrown.