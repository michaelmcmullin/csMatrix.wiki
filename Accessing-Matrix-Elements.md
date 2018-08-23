### Two-Dimensional Indexing
Individual elements in a `Matrix` instance can be accessed intuitively through indexing:
```C#
Matrix m = new Matrix(3, 2);
m.Rand(); // Fill with random numbers
// Access elements using Matrix[row, column].
double a = m[0, 0];
double b = m[2, 1];
// double error = m[3, 2]; // IndexOutOfRangeException
```
`Matrix` indices work in a similar manner to 2 dimensional arrays: they're 0-based, and accessing an element with an invalid index will throw an `IndexOutOfRangeException`.

### One-Dimensional Indexing
A `Matrix` also supports a single indexer option. This returns the elements in a row-wise order, starting at row 0, column 0, moving through all the columns in that row before moving to row 1. For example, one way to print each element of a `Matrix` to the console could be:
```C#
Matrix m = new Matrix(4);
m.Magic();
for (int i = 0; i < m.Size; i++) {
  Console.WriteLine(m[i]);
}
```
To do the same using standard indexing would look something like this:
```C#
Matrix m = new Matrix(4);
m.Magic();
for (int row = 0; row < m.Rows; row++) {
  for (int column = 0; column < m.Columns; column++) {
    Console.WriteLine(m[row, column]);
  }
}
```
### foreach
As the `Matrix` class implements `IEnumerable`, the code above can simply be written using `foreach`:
```C#
Matrix m = new Matrix(4);
m.Magic();
foreach(double element in m) {
  Console.WriteLine(element);
}
```

### Matrix.Data
The `Matrix` class also exposes a single-dimension array of its elements through its `Data` property as follows:
```C#
Matrix m = new Matrix(4);
m.Magic();
double[] elements = m.Data;
for (int i = 0; i < elements.Length; i++)
{
  Console.WriteLine(elements[i]);
}
```