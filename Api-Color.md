# class `Color` 

24-bit rgb color. 8-bit red, 8-bit green, 8-bit blue

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uint8_t `[`red`](#class_color_1a8c55aa73e839e57527559cd732bda475) | 
`public uint8_t `[`green`](#class_color_1a4f8414e1814c166da1859ce388149d78) | 
`public uint8_t `[`blue`](#class_color_1acad45c325d520d1c24ea774099821c7c) | 
`public  `[`Color`](#class_color_1a6fae8aa8b75d27cb134234e75b41caf2)`() = default` | 
`public inline  `[`Color`](#class_color_1aa71f228de4c860d6186c1c6341ccaf3b)`(const uint8_t red,const uint8_t green,const uint8_t blue)` | Construct a new [Color](#class_color)[Vector](Grafici-Wiki/Api-Vector.md#class_vector) object.
`public inline `[`Color`](#class_color)` `[`operator-`](#class_color_1a185821340c57a5a560507331052a928d)`(const `[`Color`](#class_color)` & other) const` | 
`public inline `[`Color`](#class_color)` `[`operator+`](#class_color_1af120872d8445c917e04039f4921279d3)`(const `[`Color`](#class_color)` & other) const` | 
`public inline `[`Color`](#class_color)` `[`operator*`](#class_color_1a8b5461fe42738584cb44f2ed687c0ab0)`(const float & other) const` | 
`public inline `[`R5G6B5`](Grafici-Wiki/Api-R5G6B5.md#group___colors_1ga1392ec2024e6e191876431596fc4c2c7)` `[`to_R5G6B5`](#class_color_1a77117dc0a1781a402b7e102e66ff45db)`() const` | Return the R5G6B5 representation of the color.

## Members

#### `public uint8_t `[`red`](#class_color_1a8c55aa73e839e57527559cd732bda475) 

#### `public uint8_t `[`green`](#class_color_1a4f8414e1814c166da1859ce388149d78) 

#### `public uint8_t `[`blue`](#class_color_1acad45c325d520d1c24ea774099821c7c) 

#### `public  `[`Color`](#class_color_1a6fae8aa8b75d27cb134234e75b41caf2)`() = default` 

#### `public inline  `[`Color`](#class_color_1aa71f228de4c860d6186c1c6341ccaf3b)`(const uint8_t red,const uint8_t green,const uint8_t blue)` 

Construct a new [Color](#class_color)[Vector](Grafici-Wiki/Api-Vector.md#class_vector) object.

#### Parameters
* `red` 8-bit red value 

* `green` 8-bit green value 

* `blue` 8-bit blue value

#### `public inline `[`Color`](#class_color)` `[`operator-`](#class_color_1a185821340c57a5a560507331052a928d)`(const `[`Color`](#class_color)` & other) const` 

#### `public inline `[`Color`](#class_color)` `[`operator+`](#class_color_1af120872d8445c917e04039f4921279d3)`(const `[`Color`](#class_color)` & other) const` 

#### `public inline `[`Color`](#class_color)` `[`operator*`](#class_color_1a8b5461fe42738584cb44f2ed687c0ab0)`(const float & other) const` 

#### `public inline `[`R5G6B5`](Grafici-Wiki/Api-R5G6B5.md#group___colors_1ga1392ec2024e6e191876431596fc4c2c7)` `[`to_R5G6B5`](#class_color_1a77117dc0a1781a402b7e102e66ff45db)`() const` 

Return the R5G6B5 representation of the color.

#### Returns
R5G6B5 [Color](#class_color) value

