The inverse of a `Matrix` **A** is another `Matrix` which, if multiplied by **A**, or if **A** is multiplied by it, will produce the [identity matrix](https://en.wikipedia.org/wiki/Identity_matrix).

Not all matrices are invertible. They must be square, and its [determinant](https://en.wikipedia.org/wiki/Determinant) must be non-zero (which is usually the case).

`csMatrix` supports both instance and static `Inverse()` methods, as demonstrated below.

```C#
Matrix m1 = new Matrix(3).Magic();
Matrix m2 = new Matrix(3).Magic();

m1.Inverse(); // Instance method, mutates m1
Console.WriteLine(m1);

Matrix m3 = Matrix.Inverse(m2); // Static method, m2 unaffected
Console.WriteLine(m3);

Console.WriteLine(m2 * m3); // Produces the identity matrix

// OUTPUT:
// 0.15 -0.14 0.06 
// -0.06 0.02 0.11 
// -0.02 0.19 -0.10 
// 
// 0.15 -0.14 0.06 
// -0.06 0.02 0.11 
// -0.02 0.19 -0.10 
// 
// 1.00 0.00 0.00 
// 0.00 1.00 0.00 
// 0.00 0.00 1.00 
```
As usual, the instance method mutates the `Matrix` it's called on, so the code `m1.Inverse()` will change the value of `m1`. Conversely, the static method returns a new `Matrix`, so the code `Matrix.Inverse(m1)` will leave `m1` unchanged.

## Exceptions
The `Inverse` method explicitly throws two exceptions:
* `InvalidMatrixDimensionsException` is thrown when the `Matrix` is not square.
* `NonInvertibleMatrixException ` is thrown when the `Matrix` is square, but not invertible.
Both exceptions are demonstrated in the following example:
```C#
Matrix m1 = new Matrix(3, 5);
Matrix m2 = new Matrix(3);

m1.Inverse(); // InvalidMatrixDimensionsException
m2.Inverse(); // NonInvertibleMatrixException
```