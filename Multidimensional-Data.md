# Multidimensional Data
The `MultidimensionalData` protocol provides powerful tools for handling multidimensional data of any kind. An entity following the `MultidimensionalData` protocol is essentially a multidimensional array. To prevent misunderstanding, we generally try to avoid the term "dimension" (except in the name of the package and protocol). What we can think of as one layer of a nested multidimensional array, we call "mode", the number of elements in this layer is called "modeSize". 

All elements of the `MultidimensionalData` object are stored in a big flat `values` array. Analogously (or as an extension) to row-major matrices, like they are used in C, the first mode is the one highest up in the hierarchy. This means, consecutive elements in the first mode are spread out with equal distance over the whole `values` array, whereas consecutive elements in the last mode are consecutive elements in `values`.

In a C-style nested array, the inner arrays may have various sizes in the same layer. This is not possible for this protocol. The modes can all have different sizes, but one specific mode must have the same size all the time, independent of the position in the data. We can think of a `MultidimensionalData` object as a "hypercuboid", that is not ragged.


## get, set, slice

## perform and combine
There are two functions to help implementing operations on `MultidimensionalData` objects. They reduce boilerplate code and compute automatically parallel. The first one is `performForOuterModes()`. 
```swift
func performForOuterModes(outerModes: [Int], 
                    inout outputData: [Self], 
                           calculate: (currentIndex: [DataSliceSubscript], outerIndex: [DataSliceSubscript], sourceData: Self) -> [Self], 
                         writeOutput: (currentIndex: [DataSliceSubscript], outerIndex: [DataSliceSubscript], inputData: [Self], 
                    inout outputData: [Self]) -> ())
```
We often want to operate on a subset of modes of a single data object. These modes will either be contracted and vanish, or be extracted into a new object, or in any other way treated differently than the other modes. We could call these the "inner modes". The outer modes, which we give the `performForOuterModes` function as the first argument, are all modes in the data object, that are not inner modes. The `performForOuterModes` recursively constructs nested for-loops, and for every index combination in the outer modes, the `calculate` closure will be called.
    