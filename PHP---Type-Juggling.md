**PHP 在变量定义中不需要(或不支持)明确的类型定义，变量类型是根据使用该变量的上下文所决定的。也就是说，如果把一个 `string` 值赋给变量 `$var`，`$var` 就成了一个 `string`；如果再把 `integer` 值赋给 `$var`，那`$var` 就变成了 `integer`**

***

+    PHP 在某些情况下会自动转型。
如进行加法运算`+`，如果任何一个操作数是`float`，则所有的操作数都被当成`float`，结果也是`float`。否则，操作数会被解析为`integer`，结果也是`integer`。
**注意：这些操作数本身的类型并没有改变，改变的仅是这些操作数如何被求值以及表达式本身的类型。**
+    PHP 类型强制转换
PHP 中的类型强制转换和 C 中的非常相似，在要转换的变量之前加上用括号括起来的目标类型。
The casts allowed are：
    +    `(int)/(integer)` --- `integer`
    +    `(bool)/(boolean)` --- `boolean`
    +    `(float)/(double)` --- `float`
    +    `(string)` --- `string`
    +    `(array)` --- `array`
    +    `(object)` --- `object`
    +    `(unset)` --- `NULL` (PHP 5)
    +    `(binary)/b` --- `binary` (PHP 5.2.1)

    **注意：在类型转换括号内允许有空格和制表符；`(binary)`转换和`b`前缀转换支持为 PHP 5.2.1 新增。**
    ```
$foo = (int)$bar;
$foo = ( integer )$bar;
$binary = (binary)$string;
$binary = b"binary string";
    ```













