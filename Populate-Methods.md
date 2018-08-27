With a given `Matrix` instance, there are a few methods to populate all the elements. Some only work with square matrices, as indicated below.

## All Matrix Instances
The following methods work with any `Matrix` instance, regardless of dimensions.
```C#
Matrix m = new Matrix(3, 5);

// Fill all Matrix elements with a given double value.
m.Fill(2.5);

// Fill all Matrix elements with zeros.
m.Zeros();

// Fill all Matrix elements with ones.
m.Ones();

// Fill all Matrix elements with random values between 0.0 (inclusive) and 1.0 (exclusive).
m.Rand();

// Fill all Matrix elements with random values between 0.0 (inclusive) and 1.0 (exclusive),
// specifying an integer seed value, used to calculate a consistent starting value.
m.Rand(3);
```
## Square Matrix Instances
The following methods require that the `Matrix` is square (i.e. has an equal number of rows
and columns). Attempting to call them on a non-square `Matrix` will throw an `InvalidMatrixDimensionsException`.
```C#
Matrix m = new Matrix(3);

// Create an Identity Matrix: all zeros, with ones along the main diagonal.
m.Identity();

// Create a Magic Square: the sum of each individual row, column and diagonal results in the
// same 'Magic Constant'. Values are each number between 1 and n², where n is a single dimension
// of the Matrix (3 in this case). Note that this method will also throw an InvalidMatrixDimensionsException
// if n = 2, as there is no Magic Square that can be constructed using this dimension.
m.Magic();
```
## Useful Properties
Some useful properties of `Matrix` that are relevant to the above methods include the following:
```C#
bool isMatrixSquare = m.IsSquare; // true if Matrix m is square.
bool isMatrixMagic  = m.IsMagic;  // true if Matrix m is a Magic Square
```