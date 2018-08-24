One `Matrix` instance is considered equal to another if both have the same dimensions and contain the same element values. Equality can be determined through operators (`==` and `!=`) or the `Equals` method.

Although `Matrix` is a reference type, equality tries to behave as if they're value types. This makes its usage feel more natural. If it's important to determine referential equality, use the `ReferenceEquals` method instead.

### Examples
```C#
Matrix m1 = new Matrix(3, 3);
Matrix m2 = new Matrix(3, 3);
Matrix m3 = new Matrix(5, 5);

m1.Magic();
m2.Magic();
m3.Magic();

// Equality operators
if (m1 == m2) Console.WriteLine("m1 is equal to m2!");
if (m1 == m3) Console.WriteLine("This won't print.");
if (m1 != m3) Console.WriteLine("m1 is NOT equal to m3!");

// Equals method
if (m1.Equals(m2)) Console.WriteLine("m1 is equal to m2!");
if (m1.Equals(m3)) Console.WriteLine("This won't print.");
if (!m1.Equals(m3)) Console.WriteLine("m1 is NOT equal to m3!");

// ReferenceEquals method
Matrix test = m1;
if (ReferenceEquals(m1, m2)) Console.WriteLine("This won't print.");
if (ReferenceEquals(m1, test)) Console.WriteLine("m1 and test are the same object!");
```
