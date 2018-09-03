Reduction is the process of creating a smaller `Matrix` based on the values in an original `Matrix`. This is often used to sum up all the values in each row/column, or gather statistics about the values in a `Matrix`. `csMatrix` offers two types: [simple reduction](#simple-reduction), and [statistical reduction](#statistical-reduction).

## Simple Reduction
Simple reduction uses the `ReduceDimension(MatrixDimension dimension, Func<double, double, double> op)` method. Imagine your `Matrix` represented as a spreadsheet:

. | A | B | C | Row Totals
--- | --- | --- | --- | ---
**1** | 1.0 | 2.0 | 3.0 | 6.0
**2** | 4.0 | 5.0 | 6.0 | 15.0
**Column Totals** | 5.0 | 7.0 | 9.0 |  

The table above shows two ways of adding up the values: each row can be added, giving the values `6.0` and `15.0`, or each column can be added, giving the values `5.0`, `7.0` and `9.0`. This is essentially what the `ReduceDimension` method does:

```C#
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
Matrix m2 = new Matrix(m1);
m1.ReduceDimension(MatrixDimension.Rows, (x, y) => x + y);
m2.ReduceDimension(MatrixDimension.Columns, (x, y) => x + y);
Console.WriteLine(m1);
Console.WriteLine(m2);

// OUTPUT:
// 6.00
// 15.00
// 
// 5.00 7.00 9.00
```
In this case, the supplied lambda expression takes two numbers and adds them. However, the expression can be anything: for example, to multiply each element along each row, use `m1.ReduceDimension(MatrixDimension.Rows, (x, y) => x * y);`

The lambda expression takes two parameters, called `x` and `y` in this example. If you were reducing by rows, `x` starts off as the first value in each row, and can be thought of as a running total. Then the given operation is applied continuously to the running total and the next item in that row, until the row is finished.

For example, given a row containing the values `2`, `4` and `8`, and the expression `(x, y) => x + y`, the steps are as follows:
1. `x` is set to the value `2`.
2. `y` is set to the next value, `4`.
3. `x` is set to the value of `x + y`, or `2 + 4`, so `x` now equals `6`.
4. `y` moves on to the next value, `8`.
5. `x` is set to the value of `x + y`, or `6 + 8`, so `x` now equals `14`.
6. There are no more values for this row, so its final value is `14`.
7. Repeat with the next row.

A similar process applies to reducing by columns. A static version is also available:
```C#
// ...
Matrix m3 = Matrix.ReduceDimension(m1, MatrixDimension.Rows, (x, y) => x + y);
// ...
```
`ReduceDimension` does not throw any specific exceptions, and because a `Matrix` instance stores its elements as `double` values, even an expression like `(x, y) => x / y` will not throw a `DivideByZeroException` if any element is zero.

## Statistical Reduction
Statistical reduction uses the `StatisticalReduce(MatrixDimension dimension, Func<Matrix, double> op)` method. Whereas the `ReduceDimension` method runs a custom expression on individual elements along a row or column, `StatisticalReduce` runs an expression on an *entire* row or column. This allows us to, say, get the average value of each column:

```C#
using System.Linq;
// ...
Matrix m1 = new Matrix(new double[,] { { 1.0, 2.0, 3.0 }, { 4.0, 5.0, 6.0 } });
m1.StatisticalReduce(MatrixDimension.Columns, (x) => x.Data.Average());
Console.WriteLine(m1);

// OUTPUT:
// 2.50 3.50 4.50
```
In the lambda expression above, `x` is a `Matrix` representing an individual column from `m1`. `Data` is a single-dimensional array representing all the elements from a `Matrix`, and in this case, we're using the Linq extension method `Average` as a simple way of calculating the average from each column.

If you wanted to write your own method, rather than relying on Linq, you just need a method that takes a single `Matrix` argument, and returns a double:
```C#
public static double Avg(Matrix m)
{
    double result = 0.0;
    foreach (double element in m)
    {
        result += element;
    }
    return result / m.Size;
}
```
Now this custom method can be used as follows:
```C#
m1.StatisticalReduce(MatrixDimension.Columns, (x) => Avg(x));
```
You can use this pattern to create complex reductions of `Matrix` data.