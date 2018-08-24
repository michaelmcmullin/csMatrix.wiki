### Binary Operations
Most binary arithmetic operations have a few available forms (assume `m1` and `m2` are existing `Matrix` instances, `d` is a `double` value, `op` is an operator and `Op` is a method):
```C#
static Matrix m1 op m2;  // Returns result of m1 op m2 as a new Matrix (e.g. m1 + m2).
static Matrix m1 op d;   // Returns result of d operating on each element of m1 as a new Matrix.

Matrix m1.Op(m2); // Updates the value of m1 operated on by m2. Returns m1 to allow chaining.
Matrix m1.Op(d);  // Updates the value of m1, each element operated on by d. Returns m1.

static Matrix Op(m1, m2); // Equivalent of m1 op m2.
static Matrix Op(m1, d);  // Equivalent of m1 op d.
```
Operations between two `Matrix` instances require each instance to have the correct dimensions, otherwise an `InvalidMatrixDimensionsException` will be thrown.