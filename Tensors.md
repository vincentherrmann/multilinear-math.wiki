In this package, a tensor is a `MultidimensionalData` object, that has numbers as elements. At the moment most implementations a constrained to `Float` as element type.
As a mathematical object, tensors have some additional traits.

## contravariance and covariance

## tensor operations
On the MultidimensionalData page, we've already seen examples of different operations on tensors. Many of them are very flexible and powerful, they can be used on tensors with any number of modes in any combination. The notation however is quite verbose and maybe a bit obscure. As an example, we look at how the weight gradient of a neural net layer gets computed:
```swift
let activationDerivative = activationFunction.derivative(currentPreactivations)
let previousActivations = previousLayer!.currentActivations

let preactivationGradient = multiplyElementwise(a: gradientWrtOutput, outerModesA: [], b: activationDerivative, outerModesB:[])
let weightGradient = multiply(a: previousActivations, remainingModesA: previousActivations.modeCount - 1, b: preactivationGradient, remainingModesB: preactivationGradient.modeCount - 1)
``` 
The role, that each mode of these tensors has for the operation, must be specified in additional arguments. When writing and reading this code, we have to think about all properties the tensors could potentially have, and keep them in our memory. The activations of the neural net for instance could come in a batch, or as a single vector. Because of this, the remaining modes in the `multiply` function cannot be a fixed number, but must be calculated to be the last mode in the tensor.

## abstract indices
A clearer and more elegant way to use these operations is provided by abstract indices. We can give each mode in a tensor an abstract index in form of the `TensorIndex` enum. These indices are simply latin or greek letters. The easiest way to assign abstract indices to a tensor is with a subscript: `let tensorWithIndices = tensor[.i, .j, .k]`. Tensor are structs, which means that they are passed by value. The abstract indices get passed with them of course, but furthermore, they are retained in a sensible way through all operations.
There are two constraints regarding abstract indices: First, in a single tensor, no modes can have the same abstract index. And second, if two tensors meet in a operation, modes with the same abstract index must have the same size. 
Operations based on abstract indices act differently on these modes with the same abstract index. For example, for tensor addition, subtraction, element wise multiplication and division, the modes with the same abstract index are taken as inner modes, all others as outer modes. For tensor multiplication, this corresponds to the Einstein notation: Modes with the same abstract index are summed over (`summationModes`) and vanish, the other modes remain in the product (`remainingModes`).
This allows the clear and unambiguous use of infix operators for the most common mathematical tensor operations (`+`, `-`, `°*` and `°/` for element wise multiplication and division, `*` for Einstein tensor multiplication).
The difference of two tensor products can therefore be written as
```swift
let difference = (t1[.i, .j] * t2[.j, .k]) - (t3[.i, .l, .k] * t4[.l])
```

## initialization