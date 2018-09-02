Reduction is the process of creating a smaller `Matrix` based on the values in an original `Matrix`. This is often used to sum up all the values in each row/column, or gather statistics about the values in a `Matrix`. `csMatrix` offers two types: [simple reduction](#simple-reduction), and [statistical reduction](#statistical-reduction).

## Simple Reduction
Simple reduction uses the `ReduceDimension(MatrixDimension dimension, Func<double, double, double> op)` method. 

## Statistical Reduction
Statistical reduction uses the `StatisticalReduce(MatrixDimension dimension, Func<Matrix, double> op)` method.