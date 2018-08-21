The main class in the csMatrix library is `Matrix`, which can be initialised with a number of constructors.

```C#
public Matrix(int rows, int columns)
```
Creates a new Matrix with the given number of `rows` and `columns`. Each element is of type `double` and
takes the default value of `0.0`. An `ArgumentException` will be thrown if either `rows` or `columns`
is less than 1.

```C#
public Matrix(int rows, int columns, double value)
```
Creates a new Matrix with the given number of `rows` and `columns`. Each element is of type `double` and
takes the default value supplied. An `ArgumentException` will be thrown if either `rows` or `columns`
is less than 1.

```C#
public Matrix(int dimensions)
```
Creates a new square Matrix with an equal number of rows and columns (the value `dimensions`). Each element
is of type `double` and takes the default value of `0.0`. An `ArgumentException` will be thrown if `dimensions`
is less than 1.

```C#
public Matrix(int dimensions, double value)
```
Creates a new square Matrix with an equal number of rows and columns (the value `dimensions`). Each element
is of type `double` and takes the default value supplied. An `ArgumentException` will be thrown if `dimensions`
is less than 1.

```C#
public Matrix(double[,] array)
```
Creates a new Matrix based on an existing 2-dimensional array of `double` values. Throws a `NullReferenceException`
if `array` is `null`.

```C#
public Matrix(int rows, int columns, double[] data)
```
Creates a new Matrix with the given number of `rows` and `columns`, populating the elements with values from
the `data` array. Elements are populated starting with all elements in the first row, before moving to the
next row, and so on. Throws a `NullReferenceException` is `data` is `null`. Also throws an
`InvalidMatrixDimensionsException` if the number of elements in `data` is not equal to the number of elements
in the `Matrix`.

```C#
public Matrix(Matrix m)
```
Create a new `Matrix` by copying the values of an existing `Matrix`. Throws a `NullReferenceException` if
`m` is `null`.

## Examples
```C#
// Create a new Matrix instance with 5 rows and 10 columns. All elements are set to 0.0.
Matrix m1 = new Matrix(5, 10);

// Create a new Matrix instance with 3 rows and 6 columns. All elements are set to 5.25.
Matrix m2 = new Matrix(3, 6, 5.25);

// Create a new square Matrix instance with 5 rows and 5 columns. All elements are set to 0.0.
Matrix m3 = new Matrix(3);

// Create a new square Matrix instance with 2 rows and 2 columns. All elements are set to 4.56.
Matrix m4 = new Matrix(2, 4.56);

// Create a new Matrix with 2 rows and 3 columns, based on an existing array of those dimensions.
double[,] arr1 = { { 1, 2, 3 }, { 4, 5, 6 } };
Matrix m5 = new Matrix(arr1);

// Create a new Matrix with 3 rows and 2 columns, setting each element to the values given in `arr2`.
double[] arr2 = { 1, 2, 3, 4, 5, 6 };
Matrix m6 = new Matrix(3, 2, arr2);

// Create a new Matrix with the same values as Matrix m6 above.
Matrix m7 = new Matrix(m6);
```
