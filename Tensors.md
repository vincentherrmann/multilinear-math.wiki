In this package, a tensor is a `MultidimensionalData` object, that has numbers as elements. At the moment most implementations a constrained to `Float` as element type.
As a mathematical object, tensors have some additional traits.

## contravariance and covariance


## abstract indices
Abstract indices allow short and elegant notation of basic tensor operations. We can give each mode in a tensor an abstract index in form of the `TensorIndex` enum. These indices are simply latin or greek letters. The easiest way to assign abstract indices to a tensor is with a subscript: `tensor[.i, .j, .k]`. Modes with the same abstract index must have the same size (when they operate together, anyway).  
Operations that combine tensors act differently on modes with the same abstract index. The canonical example is tensor multiplication with Einstein notation. The product consists of the outer product of the modes unique in both tensors, the modes with the same abstract index get summed over.

## initialization