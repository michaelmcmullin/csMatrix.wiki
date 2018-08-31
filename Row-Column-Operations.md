`csMatrix` supports several methods for manipulating rows and columns in a `Matrix`: [swapping](#swapping), [adding](#adding) and [removing](#removing).

## Swapping
### SwapRows methods
Swapping rows in a `Matrix` requires the zero-based index of each row to swap. When called, the original `Matrix` is updated with its rows rearranged:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
m1.SwapRows(0, 1);
Console.WriteLine(m1);

// OUTPUT:
// 4.00 5.00 6.00
// 1.00 2.00 3.00
```
The static version returns a new `Matrix` without affecting the original. The following example outputs the same result as before, but `m2` holds the swapped `Matrix`, while `m1` retains its original value:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = Matrix.SwapRows(m1, 0, 1);
Console.WriteLine(m2);
```
In both versions, accessing a row number that doesn't exist will throw an `IndexOutOfRangeException`.

### SwapColumns methods
Swapping columns in a `Matrix` requires the zero-based index of each column to swap. When called, the original `Matrix` is updated with its columns rearranged:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
m1.SwapColumns(1, 2);
Console.WriteLine(m1);

// OUTPUT:
// 1.00 3.00 2.00
// 4.00 6.00 5.00
```
The static version returns a new `Matrix` without affecting the original. The following example outputs the same result as before, but `m2` holds the swapped `Matrix`, while `m1` retains its original value:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = Matrix.SwapColumns(m1, 1, 2);
Console.WriteLine(m2);
```
In both versions, accessing a column number that doesn't exist will throw an `IndexOutOfRangeException`.

## Adding
### AddRows methods
Adding rows requires the zero-based index of where the new rows will begin. To add them to the beginning of a `Matrix`, use `0`; to add them to the end, use the total row count; or anything in between. Note that there is no existing index matching the total row count, but `AddRows` accepts this value for adding to the end of a `Matrix`. Any value beyond that will throw an `IndexOutOfRangeException`.

Other options include the number of rows to add, and a default value for elements in the new row(s). The following example adds rows to the start, middle and end of a `Matrix`:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
m1.AddRows(0, 2, 0.1); // Add two rows to the beginning of m1
m1.AddRows(3, 1, 0.2); // Add one row to the middle of m1
m1.AddRows(m1.Rows, 2, 0.3); // Add two rows to the end of m1
Console.WriteLine(m1);

// OUTPUT:
// 0.10 0.10 0.10
// 0.10 0.10 0.10
// 1.00 2.00 3.00
// 0.20 0.20 0.20
// 4.00 5.00 6.00
// 0.30 0.30 0.30
// 0.30 0.30 0.30
```
The static version of `AddRows` follows a familiar pattern. To add rows to the beginning of `m1`, without mutating it, do the following:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = Matrix.AddRows(m1, 0, 2, 0.1);
Console.WriteLine(m2);
```
After this call, `m2` stores the result of adding two rows to the beginning of `m1`, but `m1` retains its original value.

### AddColumns methods
Adding columns requires the zero-based index of where the new columns will begin. To add them to the beginning of a `Matrix`, use `0`; to add them to the end, use the total column count; or anything in between. Note that there is no existing index matching the total column count, but `AddColumns` accepts this value for adding to the end of a `Matrix`. Any value beyond that will throw an `IndexOutOfRangeException`.

Other options include the number of columns to add, and a default value for elements in the new column(s). The following example adds columns to the start, middle and end of a `Matrix`:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
m1.AddColumns(0, 2, 9.99); // Add two columns to the beginning of m1
m1.AddColumns(3, 1, 9.99); // Add one column to the middle of m1
m1.AddColumns(m1.Columns, 2, 9.99); // Add two columns to the end of m1
Console.WriteLine(m1);

// OUTPUT:
// 9.99 9.99 1.00 9.99 2.00 3.00 9.99 9.99
// 9.99 9.99 4.00 9.99 5.00 6.00 9.99 9.99
```
The static version of `AddColumns` follows a familiar pattern. To add columns to the beginning of `m1`, without mutating it, do the following:
```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = Matrix.AddColumns(m1, 0, 2, 9.99);
Console.WriteLine(m2);
```
After this call, `m2` stores the result of adding two columns to the beginning of `m1`, but `m1` retains its original value.

## Removing
### RemoveRows methods
Removing rows from a `Matrix` requires the zero-based index of the first row to remove, and a count of how many rows. For example, to remove the first two rows:
```C#
Matrix m1 = new Matrix(new double[,] {
                      { 1.0, 2.0, 3.0 },
                      { 4.0, 5.0, 6.0 },
                      { 7.0, 8.0, 9.0 } });
m1.RemoveRows(0, 2); // Removes the first two rows
Console.WriteLine(m1);

// OUTPUT:
// 7.00 8.00 9.00
```

The static version stores the result in a new `Matrix` as usual, leaving the original untouched:
```C#
Matrix m1 = new Matrix(new double[,] {
                      { 1.0, 2.0, 3.0 },
                      { 4.0, 5.0, 6.0 },
                      { 7.0, 8.0, 9.0 } });
Matrix m2 = Matrix.RemoveRows(m1, 0, 2); // Removes the first two rows
Console.WriteLine(m2);
```
Both versions will throw exceptions if attempting to remove non-existent rows, or if the number of rows to remove exceeds the number of rows in the `Matrix`.

### RemoveColumns methods
Removing rows from a `Matrix` requires the zero-based index of the first row to remove, and a count of how many rows. For example, to remove the first two rows:
```C#
Matrix m1 = new Matrix(new double[,] {
                      { 1.0, 2.0, 3.0 },
                      { 4.0, 5.0, 6.0 },
                      { 7.0, 8.0, 9.0 } });
m1.RemoveColumns(0, 2); // Removes the first two columns
Console.WriteLine(m1);

// OUTPUT:
// 3.00 
// 6.00 
// 9.00
```

The static version stores the result in a new `Matrix` as usual, leaving the original untouched:
```C#
Matrix m1 = new Matrix(new double[,] {
                      { 1.0, 2.0, 3.0 },
                      { 4.0, 5.0, 6.0 },
                      { 7.0, 8.0, 9.0 } });
Matrix m2 = Matrix.RemoveColumns(m1, 0, 2); // Removes the first two columns
Console.WriteLine(m2);
```
Both versions will throw exceptions if attempting to remove non-existent columns, or if the number of columns to remove exceeds the number of columns in the `Matrix`.