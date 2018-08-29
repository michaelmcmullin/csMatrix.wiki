The transpose of a `Matrix` is where the rows become its columns, and its columns become its rows. For example, given the matrix:
```
0 1 2
3 4 5
```
The transpose of the above matrix is:
```
0 3
1 4
2 5
```

## Transpose(bool)
In `csMatrix`, the transpose of an instance is achieved using the `Transpose(bool)` method. This takes a single parameter indicating whether the transpose should be carried out by simply accessing elements differently, without physically moving any data; or by moving the data around.

Both methods have their pros and cons. Calling `Transpose(true)` is a quick operation, because it simply sets a flag indicating that future requests for, say, `myMatrix[1,2]` will be interpreted internally as `myMatrix[2,1]`. However, it also means that any subsequent operations will have to do extra calculations, so it could work out slower overall.

On the other hand, `Transpose(false)` takes longer, as it has to move all the `Matrix` data around. Once done, however, subsequent operations run as normal, without having to take new element positions into consideration.

To check if a `Matrix` instance is transposed using the first method, use the `bool IsTransposed` property.

```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = new Matrix(m1);

m1.Transpose(true);
m2.Transpose(false);

Console.WriteLine(m1.IsTransposed);
Console.WriteLine(m1);
Console.WriteLine(m2.IsTransposed);
Console.WriteLine(m2);

// OUTPUT:
// True
// 1.00 4.00
// 2.00 5.00
// 3.00 6.00

// False
// 1.00 4.00
// 2.00 5.00
// 3.00 6.00
```

Note that this method mutates the instance its called on and returns a reference to itself, supporting fluent syntax. To leave the original instance untouched, consider using the static version, described next. 

## Matrix.Transpose(Matrix)
The static version of Transpose returns a new `Matrix` instance. Only one version is supported, where the data has been moved to its final place. In other words, `IsTransposed` will return `false` on the resulting instance.

```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = Matrix.Transpose(m1);

Console.WriteLine(m2.IsTransposed);
Console.WriteLine(m2);

// OUTPUT:
// False
// 1.00 4.00
// 2.00 5.00
// 3.00 6.00
```