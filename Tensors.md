In this package, a tensor is a `MultidimensionalData` object, that has numbers as elements. At the moment most implementations a constrained to `Float` as element type.
As a mathematical object, tensors have some additional traits.

## contravariance and covariance

## tensor operations
On the MultidimensionalData page, we've already seen examples of different operations on tensors. Many of them are very flexible and powerful, they can be used on tensors with any number of modes in any order. The notation however is a bit cumbersome and obscure. As an example, we look how the weight gradients of a neural net layer get computed:
```swift
let activationGradient = activationFunction.derivative(currentPreactivations)
let previousActivations = previousLayer!.currentActivations

let preactivationGradient = multiplyElementwise(a: gradientWrtOutput, outerModesA: [], b: activationDerivative, outerModesB:[])
let weightGradient = multiply(a: previousActivations, remainingModesA: previousActivations.modeCount - 1, b: preactivationGradient, remainingModesB: preactivationGradient.modeCount - 1)
``` 

## abstract indices
Abstract indices allow short and elegant notation of basic tensor operations. We can give each mode in a tensor an abstract index in form of the `TensorIndex` enum. These indices are simply latin or greek letters. The easiest way to assign abstract indices to a tensor is with a subscript: `tensor[.i, .j, .k]`. Modes with the same abstract index must have the same size (when they operate together, anyway).  
Operations that combine tensors act differently on modes with the same abstract index. The canonical example is tensor multiplication with Einstein notation. The product consists of the outer product of the modes unique in both tensors, the modes with the same abstract index get summed over.

## initialization