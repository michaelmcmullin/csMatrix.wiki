Extraction is the process of retrieving a section out of one `Matrix` instance. `csMatrix` supports extracting [rows](#extractrows), [columns](#extractcolumns) and arbitrary rectangles.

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