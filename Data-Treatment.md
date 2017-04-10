# Data Treatment

This page discusses the treatment of data after it is given to the engine, including normalization and representation.

## Scaling

I've found a way to scale data and unscale the coefficients appropriately without creating an issue with negative exponents.

Scaling will be applied after the term is computed. Originally, the concept was to scale each column of the input data matrix, then apply exponentiation or product ( **scale( X<sub>i</sub> )<sup>2</sup> * scale( X<sub>j</sub> )** ). This is problematic because after centering (part of scaling), some data may be close to 0 and unusable for negative exponents.

### The solution
Scale after the term is computed... ( **scale( X<sub>i</sub><sup>2</sup> * X<sub>j</sub> )** ). This should seem intuitive, since it is the easiest way to guarantee &mu; = 0 and &sigma; = 1. Unscaling the coefficients is as simple as dividing by the original standard deviations for each column.

**T<sub>scaled</sub> = (T - &mu;<sub>T</sub>) / &sigma;<sub>T</sub>**, for term T

**&beta;<sub>i,unscaled</sub> = &beta;<sub>i</sub> / &sigma;<sub>i</sub>**

### The catch
If the intercept is included, its coefficient must be unscaled in a special way: Take its weight provided by least squares, and subtract the original mean from every other column times the sign of the weight of the corresponding column. **NOTE: Unlike the other columns, the intercept cannot be divided by its standard deviation (which is 0).**

**&beta;<sub>0,unscaled</sub> = &beta;<sub>0</sub> - &Sigma;(&mu;<sub>i</sub> * sign(&sigma;<sub>i</sub>))**