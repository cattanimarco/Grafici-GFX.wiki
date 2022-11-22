# class `DataFunction` 

```
class DataFunction
  : public DataParametric
```  

Data source generated from a function.

Importation of librairies

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DataFunction`](#class_data_function_1adf504af1df7e76b340a6558d9a9cb00f)`(size_t size,float(*)(size_t) fn)` | Construct a data source from a given function [f(0) .. f(size-1)].
`public inline  `[`DataFunction`](#class_data_function_1ab1149061df67b0bd69d9043e59312245)`(size_t size,float(*)(size_t) fn,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > range)` | Construct a data source from a given function [f(0) .. f(size-1)].
`protected inline virtual float `[`at`](#class_data_function_1a7462ec7bdc3ae9d7001ca367d5934122)`(size_t idx) const` | 

## Members

#### `public inline  `[`DataFunction`](#class_data_function_1adf504af1df7e76b340a6558d9a9cb00f)`(size_t size,float(*)(size_t) fn)` 

Construct a data source from a given function [f(0) .. f(size-1)].

#### Parameters
* `size` size of the data source 

* `fn` function to compute the value of each data point

#### `public inline  `[`DataFunction`](#class_data_function_1ab1149061df67b0bd69d9043e59312245)`(size_t size,float(*)(size_t) fn,`[`Range`](Grafici-Wiki/Api-Range.md#class_range)`< float > range)` 

Construct a data source from a given function [f(0) .. f(size-1)].

#### Parameters
* `size` size of the data source 

* `fn` function to compute the value of each data point 

* `range` value range against which f() is normalized

#### `protected inline virtual float `[`at`](#class_data_function_1a7462ec7bdc3ae9d7001ca367d5934122)`(size_t idx) const` 

