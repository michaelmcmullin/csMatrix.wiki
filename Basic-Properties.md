The `Matrix` class has a few useful fundamental properties.

### Dimensions
Properties exist to determine the dimensions and overall size of a `Matrix`. Given an existing `Matrix`, `m`, these are:
```C#
int r = m.Rows;     // the number of rows in Matrix m
int c = m.Columns;  // the number of columns in Matrix m
int s = m.Size;     // the total number of elements in Matrix m
```
In addition, an array of dimensions is available through the `Dimensions` property:
```C#
int[] dimensions = m.Dimensions;
int rows = m.Dimensions[0];
int columns = m.Dimensions[1];
```
This array always contains two elements.

### Square Matrix
A few properties are aimed at square `Matrix` instances (i.e. equal number of rows and columns). They are:
```C#
bool isItSquare = m.IsSquare; // true if the Matrix m is square
bool isItMagic  = m.IsMagic;  // true if the Matrix m is a Magic Square
```

### Transposed Matrix
The Transpose of a `Matrix` is a `Matrix` that is flipped over its diagonal, so in simple terms, the rows become columns, and columns become rows. This will be dealt with in more detail in another page. `csMatrix` supports two ways of handling this operation, one of which is simply leaving the elements in place and reinterpreting what each index refers to. This speeds up the Transpose operation itself considerably, although further operations may be slower.

To check if a `Matrix` has been transposed in this way, use the following property:
```C#
bool isTransposed = m.IsTransposed;  // true if the Matrix m is transposed
```
Note that the second method for transposing a `Matrix` actually moves each element to its new location, which is slower, but subsequent operations should have better performance. The resulting `Matrix` is considered to be a 'normal' `Matrix` at this point, so the above call will return `false`.