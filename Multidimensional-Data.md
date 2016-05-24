# Multidimensional Data
The `MultidimensionalData` protocol provides powerful tools for handling multidimensional data of any kind. An entity following the `MultidimensionalData` protocol is essentially a multidimensional array. To prevent misunderstanding, we generally try to avoid the term "dimension" (except in the name of the package and protocol). What we can think of as one layer in a nested multidimensional array, we call "mode", the number of elements in this layer is called "modeSize". 

All elements of the `MultidimensionalData` object are stored in a big flat `values` array. Analogously (or as an extension) to row-major matrices, like they are used in C, the first mode is the one highest up in the hierarchy. This means, consecutive elements in the first mode are spread out with equal distance over the whole `values` array, whereas consecutive elements in the last mode are consecutive elements in `values`.

In a C-style nested array, the inner arrays may have various sizes in the same layer. This is not possible for this protocol. The modes can all have different sizes, but one specific mode must have the same size all the time, independent of the position in the data. We can think of a `MultidimensionalData` object as a "hypercuboid" that is not ragged.


## get, set, slice

## perform and combine
There are two functions to help implementing operations on `MultidimensionalData` objects. They reduce boilerplate code and provide automatic parallel computation.
 
### performForOuterModes 
```swift
func performForOuterModes(outerModes: [Int], 
                    inout outputData: [Self], 
                           calculate: (currentIndex: [DataSliceSubscript], outerIndex: [DataSliceSubscript], sourceData: Self) -> [Self], 
                         writeOutput: (currentIndex: [DataSliceSubscript], outerIndex: [DataSliceSubscript], inputData: [Self], inout outputData: [Self]) -> ())
```
We often want to operate on a subset of modes of a single data object. These modes will either be contracted and vanish, or be extracted into a new object, or in any other way treated differently than the other modes. We could call these the "inner modes". The outer modes, which we give the `performForOuterModes` function as the first argument, are all modes in the data object, that are not inner modes. `performForOuterModes` recursively constructs nested for-loops, and for every index combination in the outer modes the `calculate` and `writeOutput` closures will be called.

Before we call `performForOuterModes`, the output data objects (or probably only one object in many cases) have to be created (e.g. with `zeros()`) and then given in an array as the `outputData` argument to the function.

The `calculate` closure will be called asynchronously by the `performForOuterModes` function and provided with three arguments: 
- `currentIndex`: The indices in `self` that are currently affected. If we slice `self` with the `currentIndex`, we will get a data object with only the inner modes, but every time `calculate` gets called it will contain different values.
- `outerIndex`: The current index in only the outer modes. Although it is an `DataSliceSubscript` array, it defines the position of exactly one element of the outer modes.
- `sourceData`: Simply `self`, has to passed in as an argument because of the parallel computation.

One or several results have to be returned as an array. These results will be written synchronously to the `outputData` object by the `writeOutput` closure (technically this could also be done asynchronously, but then the dispatch engine gets confused). Here we have four arguments:
- `currentIndex` and `outerIndex`: Same as for `calculate`.
- `inputData`: Exactly the array of data objects returned by `calculate`. This has to be written to the `outputData`.
- `inout outputData`: Reference to the array of data objects given to the `performForOuterModes` function.

One of the simplest examples for the `performForOuterModes` function is the [`sum( overModes: )`](https://github.com/vincentherrmann/multilinear-math/blob/33266fc26490e65197edccc8cf15aeb127950ba4/Sources/TensorOperations.swift#L15-L29) function for tensors. Here the modes that will be summed are the inner modes and will be contracted, i.e. they vanish. The `outputData` tensor will have only the remaining, the outer modes. In `calculate`, the values from `currentIndex` slice are summed and a single scalar tensor (wrapped in an array) is returned. In `writeOutput`, this scalar is then written to the `outerIndex` in the `outputData`.

Slightly more complex is the [`normalize( overModes: )`](https://github.com/vincentherrmann/multilinear-math/blob/33266fc26490e65197edccc8cf15aeb127950ba4/Sources/TensorOperations.swift#L36-L62) function for tensors. We can define an arbitrary set of modes that will be normalized. Along these modes, the normalized tensor will have mean zero and a standard deviation of one. All modes that will not be normalized are the outer modes. This function has three `outputData` objects: the normalized tensor, the mean tensor, and the deviation tensor. The normalized tensor will obviously have the same modes as the tensor that gets normalized, only with scaled and shifted elements. Mean and deviation tensor will only have the outer modes, containing mean and deviation of the corresponding slice of normalized inner modes. In the `calculate` closure, the values of the `currentIndex` slice get normalized by a standard array normalization function. The normalized values get returned as a tensor with all inner modes, mean and deviation as scalar tensors. In `writeOutput`, the normalized slice is written to the `currentIndex` of the normalized tensor, mean and deviation are written to the `outerIndex` of the mean or deviation tensor respectively.

### combine
```swift
func combine<T: MultidimensionalData>(a: T, forOuterModes outerModesA: [Int], 
                                 with b: T, forOuterModes outerModesB: [Int], 
                       inout outputData: [T],
                              calculate: (indexA: [DataSliceSubscript], indexB: [DataSliceSubscript], outerIndex: [DataSliceSubscript], sourceA: T, sourceB: T) -> [T],
                            writeOutput: (indexA: [DataSliceSubscript], indexB: [DataSliceSubscript], outerIndex: [DataSliceSubscript], inputData: [T], inout outputData: [T]) -> ())
```
    