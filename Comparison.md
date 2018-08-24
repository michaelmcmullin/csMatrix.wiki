Comparison functionality is at an early stage. For now, only one method is available, `HasSameDimensions(Matrix)`, which compares the dimensions of two `Matrix` instances.

```C#
Matrix m1 = new Matrix(3, 4);
Matrix m2 = new Matrix(3, 4);
Matrix m3 = new Matrix(5, 5);

if (m1.HasSameDimensions(m2)) Console.WriteLine("m1 and m2 have the same dimensions");
if (m1.HasSameDimensions(m3)) Console.WriteLine("This won't print");
```
More functionality is currently being worked on, so stay tuned!