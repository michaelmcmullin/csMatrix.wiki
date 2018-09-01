Extraction is the process of retrieving a section out of one `Matrix` instance. `csMatrix` supports extracting [rows](#extractrows), [columns](#extractcolumns) and [arbitrary rectangles](#extract).

## ExtractRows
You can extract a number of rows from a `Matrix` instance using the `ExtractRows(int row, int count)` method. This takes `count` number of rows from a `Matrix` instance, starting at index `row`. As always, zero-indexing is used, so the first row is `0`, then `1`, and so on.

It has the effect of discarding all elements that are *not* in the given rows. A static version is also available where you need to leave your instance untouched - `ExtractRows(Matrix m, int row, int count)`. Both forms are demonstrated below:

```C#
Matrix m1 = new Matrix(new double[,] {
                        { 1.0, 2.0, 3.0 },
                        { 4.0, 5.0, 6.0 },
                        { 7.0, 8.0, 9.0 } });
Matrix m2 = new Matrix(m1);
m1.ExtractRows(1, 2);  // Instance method
Matrix m3 = Matrix.ExtractRows(m2, 0, 1); // Static method

Console.WriteLine(m1);
Console.WriteLine(m3);

// OUTPUT:
// 4.00 5.00 6.00
// 7.00 8.00 9.00
//
// 1.00 2.00 3.00
```
An `IndexOutOfRangeException` is thrown when attempting to extract rows outside the valid range.

## ExtractColumns
You can extract a number of columns from a `Matrix` instance using the `ExtractColumns(int column, int count)` method. This takes `count` number of columns from a `Matrix` instance, starting at index `column`. As always, zero-indexing is used, so the first column is `0`, then `1`, and so on.

It has the effect of discarding all elements that are *not* in the given columns. A static version is also available where you need to leave your instance untouched - `ExtractColumns(Matrix m, int column, int count)`. Both forms are demonstrated below:

```C#
Matrix m1 = new Matrix(new double[,] {
                        { 1.0, 2.0, 3.0 },
                        { 4.0, 5.0, 6.0 },
                        { 7.0, 8.0, 9.0 } });
Matrix m2 = new Matrix(m1);
m1.ExtractColumns(1, 2);  // Instance method
Matrix m3 = Matrix.ExtractColumns(m2, 0, 1); // Static method

Console.WriteLine(m1);
Console.WriteLine(m3);

// OUTPUT:
// 2.00 3.00
// 5.00 6.00
// 8.00 9.00
// 
// 1.00
// 4.00
// 7.00
```
An `IndexOutOfRangeException` is thrown when attempting to extract columns outside the valid range.

## Extract
You can extract an arbitrary number of rows and columns from a `Matrix` instance using the `Extract(int startingRow, int startingColumn, int rows, int columns)` method. This takes `rows` number of rows and `columns` number of columns from a `Matrix` instance, starting at index `[startingRow, startingColumn]`. As always, zero-indexing is used, so the first row begins `[0, 0]`, then `[0, 1]`, and so on.

It has the effect of discarding all elements that are *not* in the given dimensions. A static version is also available where you need to leave your instance untouched - `Extract(Matrix m, int startingRow, int startingColumn, int rows, int columns)`. Both forms are demonstrated below:

```C#
Matrix m1 = new Matrix(new double[,] {
                        { 1.0, 2.0, 3.0 },
                        { 4.0, 5.0, 6.0 },
                        { 7.0, 8.0, 9.0 } });
Matrix m2 = new Matrix(m1);
m1.Extract(0, 0, 2, 2);  // Instance method
Matrix m3 = Matrix.Extract(m2, 1, 1, 2, 2); // Static method

Console.WriteLine(m1);
Console.WriteLine(m3);

// OUTPUT:
// 1.00 2.00
// 4.00 5.00

// 5.00 6.00
// 8.00 9.00
```
An `IndexOutOfRangeException` is thrown when attempting to extract elements outside the valid range.

Another version of extract replaces the `startingRow` and `startingColumn` parameters with a single index, which has a range of `0` to the number of elements in the `Matrix`, minus 1. In the example above, index `[0, 0]` can be replaced with simply `0`, `[0, 1]` with `1`, `[1, 0]` with `3` (because there are 3 columns per row), and so on. A portion of the above code could be rewritten as:

```C#
// ...
m1.Extract(0, 2, 2);  // Instance method
Matrix m3 = Matrix.Extract(m2, 4, 2, 2); // Static method
// ...
```