## linear regression
For linear regression, there exists an closed form solution, which is implemented in the function [`linearRegression()`](https://github.com/vincentherrmann/multilinear-math/blob/0f3aca7816a7100c9c727254ca2f8fdddb2ef296/Sources/LinearRegression.swift#L11-L28). But it can also be calculated using gradient descent, which can serve as a very simple example for the optimization of a cost function.    

The [`LinearRegressionEstimator`](https://github.com/vincentherrmann/multilinear-math/blob/master/Sources/LinearRegression.swift) class is defined, implementing the `ParametricTensorFunction` protocol. Here, the output function and the gradients with respect to the parameters and the input are implemented. The `LinearRegressionCost`, following the `CostFunction` protocol, defines simply the squared error cost of an estimate, given the target. Also the gradient of the cost with respect to the estimate is implemented. The initializer of `LinearRegressionCost` automatically creates the appropriate `LinearRegressionEstimator`. It does not make much sense to train linear regression with stochastic gradient descent, except maybe for really huge data sets, but if we wanted to, it would be done like this:
```swift
var costFunction: CostFunction = LinearRegressionCost(featureCount: 200)   
stochasticGradientDescent(costFunction, inputs: trainData, targets: trainTargets, updateRate: 0.5, convergenceThreshold: 0.001, maxLoops: 10000, minibatchSize: 64)
```

## logistic regression
[Logistic regression](https://github.com/vincentherrmann/multilinear-math/blob/master/Sources/LogisticRegression.swift) works very similarly to the optimizable linear regression. The output values are additionally fed into the sigmoid function function to produce some value between 0 and 1. The sigmoid function is provided by the `Sigmoid` struct, implementing the `ActivationFunction` protocol. An `ActivationFunction` is some nonlinear function and its derivative, which we need for calculating the gradients. 

For logistic regression, we don't use the squared error cost, but negative log likelihood. Training logistic regression looks exactly the same:
```swift
var costFunction: CostFunction = LogisticRegressionCost(featureCount: 200)
stochasticGradientDescent(costFunction, inputs: trainData, targets: trainTargets, updateRate: 0.5, convergenceThreshold: 0.001, maxLoops: 10000, minibatchSize: 64)
```