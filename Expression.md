## Expression
### Functions and values
While expressions are not exclusively used for `ConnectedTexture`, we can use `ConnectedTexture` expressions to explain how expressions work in general. More details about specific types of expressions can be found below. 

`ConnectedTexture` expressions are used to determine when a child texture should be rendered. This is done by creating an expression that returns a `boolean` (`true` or `false` value). Let's say that one of the child textures is to be shown only if the block above is empty. The expression we would use is `existsBlock[u]`. There are two things to pay attention to, we have a function called `existsBlock` and a value called `u`. 

The reason that `existsBlock` is interpreted as a function is because it is followed by square brackets `[]` while the `u` is not, making it be interpreted as a value. 

The square brackets contain the values passed to the function, called _arguments_. Different functions require different amounts of arguments (sometimes a function can work with for example 1 _or_ 2 arguments), and those arguments need to be of a specific type, depending on the function. 

In this case, `existsBlock` will accept a `position` as an argument, and will return `true` or `false` depending on whether a `static_block` exists in the position provided, on any `ObjectLayer`. We are providing the function with one argument, the value `u`. `u` (stands for "up") is a special value representing the relative position one square above the block we are evaluating the texture for. This means that `existsBlock[u]` will check if there exists a block at position `u`, which is one block above the current block.

We could also do the same but replace `u` with `d` (down), `l` (left), `r` (right), `ul` (up and left diagonally), `ur`, `dl` or `dr`.

We could also add another argument to the `existsBlock` function, as it supports more than one argument. The first argument is always the position we are checking, and all following arguments should be a `string` with the name of the `ObjectLayer` that we want to check. Any value that doesn't have a predefined special value is interpreted as a string, or an integer if it contains only numbers. 

`u` is predefined as a relative position, but if we have the following expression `existsBlock[u, foreground]`, since `foreground` does not have a predefined value (a list of special values as well as all functions can be found below), it is read as a `string`. `existsBlock` will then take that `string`, and interpret it as an `ObjectLayer`. Note that `foreground` is not _actually_ an `ObjectLayer`, merely a `string` representing one by using the name of the desired `ObjectLayer`. Since the function expects there to be a `string` representing an `ObjectLayer`, it will be converted by trying to find an `ObjectLayer` with the name `foreground`. Notice also that a comma `,` is used to separate arguments.

This means that `existsBlock[u, foreground]` returns `true` or `false` depending on if there exists a block above the one being evaluated, specifically on the `foreground` layer. Since `existsBlock` can accept an unlimited number of `ObjectLayer` arguments, here's another example with two layers `existsBlock[u, foreground, background, example_layer]`. The function expects the position to always be first, and the layers after. This example will check if a block exists above the one being evaluated, on the `foreground`, `background`, or `example_layer` layers. If a block exists on _any_ of these, it will return true.

> [!WARNING]
> Values are, like names for block definitions, only allowed to use alphanumeric characters (upper and lower case), as well as the underscore `_` and hyphen or minus `-`. Any attempt at using other characters will result in the expression being interpreted incorrectly. 

### Objects

Next, we can us the `this` value. It is a special predefined value containing the `BlockLike` of the block that the `ConnectedTexture` is being evaluated for. Note that this _is_ an object, not just a `string`. Object types are generally not used directly, but they have attributes that can be accessed and used. These attributes are called fields and function as values. For `BlockLike` objects, there is, among others, an attribute called `layer`, containing the name of the `ObjectLayer` the block exists on, in the form of a `string`.

The way we access the field `layer` is like this `this.layer`. The dot `.` is used to denote that we want to access a field of an object, in this case `layer`. If the block we are evaluating the `ConnectedTexture` for is on the `foreground` layer, `this.layer` will have the value of `foreground`. 

We can use this value just like any other, we could, for example, write an expression like this `existsBlock[u, this.layer]`. This expression now checks for a block above the one being evaluated on the layer of the block being evaluated. If the block happens to be on the `background` layer, the function will check for a block on the `background` layer because `this.layer` will have the value `background`.

Another function that `ConnectedTexture` expressions have access to is the `block` function. This function retrieves the `BlockLike` object at a specified position, which is the first argument, with an optional second argument that specifies the layer to retrieve the block from (defaults to getting the block from the same layer as the one being evaluated). For example, `block[u]` retrieves the block above the one being evaluated, on the same layer it's on. Since this is a `BlockLike` object, we can access fields from it. `block[u].name` accesses the `name` field from the block above, on the same layer. 

> [!NOTE]
> Certain functions, like `block`, can return a `null` value. The `block` function returns `null` if no block was found at the specified position and layer. When accessing a field from a `null` value, we will also get a `null` value. So, if `block[u]` happens to return `null`, then `block[u].name` will also return `null`.

### Comparison Operators

There are many cases we want to be able to compare different values, for example to check if the name of the block above is equal to a predefined value. We might want to check if the block above is a `stone` block or not. We do this with the equals operator, which has two valid ways of writing it, `=` and `==`. In the scenario above, we would write `block[u].name = stone`. As mentioned previously, `block[u]` is the block object above, `block[u].name` is the name of the block above (as a string). `stone` is interpreted as a `string` as it has no predefined value, and the equals operator then checks if they are equal or not, returning `true` or `false`. In pseudo code form, the expression says "return whether the name of block[u] is equal to `stone`". There is also a "not equal" operator (written `!=`) that returns `true` if the two objects are _not_ equal and `false` if the are equal. `block[u].name != stone` checks if the block above on the same layer is not stone. These two operators can compare anything, for example numbers, strings, objects and `null` values. Comparing different object types will give the result that the objects are not equal. In the `block[u].name = stone` example, it will return false not only if `block[u]` isn't a stone block, but also if `block[u]` is `null`.

> [!WARNING]
> While the equals and not equals operators can compare anything, be careful comparing certain objects as it may have a different outcome than you'd expect. In general, you can compare any data types, including boolean values (`true` and `false`), numbers, and strings. Comparing objects, such as `BlockLike`, is different depending on the object type. By default, objects will only count as being equal each other if they are the _same_ object, not if they're _identical_ objects. So, `block[u] = block[d]` is never going to return true unless both are `null`. Even if both are `stone` blocks, they are _different_ `stone` blocks in different parts of the computers memory. `this = this` is always going to return true, as we are comparing an object to itself. 
>
> There are, however, objects that support comparing when identical. This has to be explicitly added, and examples include `position` objects (are equal as long as the `x` and `y` position of both `position` objects are equal) and `string`, which is technically an object and not a data type. It's designed to function as close to a data type as possible though, and therefore will compare as equal as long as the contents of both strings are equal.

### Arithmetic Operators

When working with numbers, you'll have access to the four basic arithmetic operations, multiplication `*`, division `/`, addition `+` and subtraction `-`. They work the same way that they do in math, with the same priority and all, with the exception of division. Since only integers are supported, dividing 5 by 2 doesn't really work as you'd get 2.5. Instead, the decimal part is simply discarded, leaving us with 2. 

There are also parentheses, and they work not only on numbers but on other operators as well. More on this in the next section.
*
### Boolean Operators

There are also special operators for boolean values, not just numbers. The big three, which are the ones supported here, are (in order of priority) the `not` operator, the `and` operator, and the `or` operator. 

The `not` operator is the simplest, it takes the value in front of it and inverts it. `not true`, for example, has a value of `false`. It can also be written (and usually is) with an exclamation mark ´!´, which typically goes right next to the value to be inverted, without a space: `!true`. Here's a practical example `!existsBlock[r]`, which returns `true` if there does not exist a block to the right, instead of if there does exist a block there. 

The `and` operator takes the two values on either side, and returns a `true` only if both the other values are `true`. ´existsBlock[l] and existsBlock[r]´ returns true only is there is both a block to the left AND right. The operator can also be written with a single or double ampersand, `&` or `&&`. 

The `or` operator works just like the and operator except that if returns true if _either one_ of the values is true. ´existsBlock[l] or existsBlock[r]´ returns true if there is a block to the left OR to the right. It too, has alternate ways of writing it, with single or double vertical lines, `|` or `||`.

> [!IMPORTANT]
> Parentheses are especially important when dealing with boolean operators. If we have two boolean values, `a` and `b`, then `!a & b` is very different from `!(a & b)`. The first will return true if `a` is false and `b` is true, the other will return true as long as `a` and `b` are not true at the same time. 
> 
> If we instead have three values, `a`, `b` and `c`, then `a & b | c` is different from `a & (b | c)`. The