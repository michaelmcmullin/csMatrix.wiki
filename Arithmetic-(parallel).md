When working with large matrices, arithmetic operations could potentially take a long time. `csMatrix` allows the default arithmetic operations to be replaced with ones that work in parallel. All you need to do is add the following line:
```C#
Matrix.Arithmetic = new csMatrix.Arithmetic.ParallelOperations();
```
After that, all the supported arithmetic operations may run in parallel. This can make a significant difference to the performance of your code.

Before using this in production, please test to make sure it isn't having a detrimental effect on other processes.