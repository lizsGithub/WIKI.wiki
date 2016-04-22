**自 PHP 5.4 起，可以用短数组定义语法，即可以用 `[]` 代替 `array()`。**
**自 PHP 5.4 起，可以用数组间接引用函数或方法调用的结果(之前只能通过一个临时变量)。**
**自 PHP 5.5 起，可以用数组间接引用一个数组原型。**
```
// on PHP 5.4
function func() {
    return [0, 1, 2];
}
$secondElement = func()[1];
```

***

`key` 可以是 *integer* 或者 *string*。`value` 可以是任意类型。
此外，`key` 会有如下强制转换：
+    包含有合法整型值的字符串会被转换为整型。例如，键名为 `"8"` 实际会被存储为整数 `8`。但是，`"08"` 则不会强制转换，因为其不是一个合法的十进制数值。
+    浮点数也会被转换为整型，意味着其小数部分会被舍去。例如，键名`8.8`实际会被存储为`8`。
+    布尔值也会被转换成整型。即键名`true`实际会被存储为`1`，而键名`false`会被存储为`0`。注意，是布尔值，不是字符串`"true"`和`"false"`。
+    `null`会被转换为空字符串，即键名`null`实际会被存储为 `""`。
+    数组和对象不能被用为键名。否则会导致警告：`illegal offset type`。
+    常量和变量作为键名不用加引号。如，用已经定义好的常量 `E_ALL` 作为数组的索引：`$example[E_ALL]`。如果，常量 `E_ALL` 表示的值为 `1`，实际上，`$example[E_ALL]` 和 `$example[1]` 是一样的。 

***

**如果在数组定义中多个单元都使用了同一个键名，则只有最后一个有效，之前的都会被覆盖。**
```
$example = array(
    1    =>    "a",
    "1"    =>    "b",
    1.9    =>    "c",
    true    =>    "d",
    "true"    =>    "e",
);
var_dump($example);
```
The above example will output:
```
array(2)(
    [1]    =>    "d",   
    "true"    =>    "e",
);
```

***

**`key` 为可选项。如果未指定，PHP 将自动使用之前用过的最大 *integer* 键名加 1 作为新的键名 **
```
$example = array( "a", "b", 6 => 'c', 'd' );
var_dump($example);
```
The above example will output:
```
array(4) {
    [0]=>
    string(1) "a"
    [1]=>
    string(1) "b"
    [6]=>
    string(1) "c"
    [7]=>
    string(1) "d"
}
```
**可以用方括号或花括号来访问数组单元。如，`$example[6]` 和 `$example{6}` 效果是相同的。**

***

**新建数组单元时，可以通过指定键名来添加，也可以省略键名。**
```
$arr[] = 1;
```
**如果数组 `$arr` 还不存在，将会新建一个数组 `$arr`。如果数组 `$arr` 已经含有值了，就会取当前最大整数索引值加 1 来作为新添加单元的键名。如果当前还没有整数索引，则键名将为 0。
注意，这里所使用的最大键名不一定就是当前就在数组中。它只要在上次数组重新生成索引后就已经存在过就行了。**
```
$arr = array(0, 1, 2, 3);
// 删除数组中所有元素，但保持数组本身不变
foreach( $arr as $k => $v ) {
    unset( $arr[$k] );
}
// 用省略键名方法添加一个单元
$arr[] = 4;
print_r($arr);
// 重新索引
$arr = array_values($arr);
$arr[] = 5;
print_r($arr);
```
The above example will output:
```
Array
(
    [3] => 4
)
Array
(
    [0] => 4
    [1] => 5
)
```
>    `unset()` 删除数组中的某个键值对
      `array_values()` 返回一个包含给定数组中所有键值的数组，但不保留键名。被返回的数组将使用整型值键，从 0 开始。

***

对于任意 `integer`，`float`，`string`，`boolean`和`resource`类型，如果将一个值转换为数组，将得到一个仅有一个元素的数组，其下标为`0`，该元素即为此标量的值。也就是说，`(array)$scalarValue` 与 `array($scalarValue)` 完全是一样的。

***

自 PHP 5 起，可以通过引用传递来直接改变数组的值。
```
// 将数组的值全部改为大写字母
$example = array( 'a', 'b', 'c', 'd' );
// workaround for older versions
foreach( $example as $key => $value ) {
    $example[$key] = strtoupper($value);
}
// since php 5
foreach( $example as &$value ) {
    $value = strtoupper($value);
}
// 注意，执行完`foreach`之后，`$value`是还存在的，要删除 `$value`，避免给`$value`赋值，将改变数组 `$example` 的最后一个值。
unset($value);
```
可以通过引用运算符`&`来使两个数组在其中一个改变之后，都保持一样。
```
$arrayB = $arrayA;
// 当 $arrayA 改变之后，$arrayB 和 $arrayA 就不能够保持一样了
$array[] = 2;
// 用引用符号来拷贝数组
$arrayB = &$arrayA;
// 当 $arrayA 改变之后，它们会保持一样
$arrayA[] = 2;
```

***

`object` 类型转换为 `array`，其单元为该对象的**属性**。`object`的属性的变量名会转换为数组的键名。不过有几点例外：
+    整数属性不可访问；
+    私有变量前会加上类名作为前缀；
+    保护变量会加上一个`*`作为前缀。
```
class Test {
    public $a = 1;
    private $b = 'a';
    protected $c = 3;
    function funcD() {
        return 4;
    }
}
var_dump( (array)new Test() );
```
The above example will output:
```
array(3) {
    ["a"]=>
    int(1)
    ["Testb"]=>
    string(1)"a"
    ["*c"]=>
    int(3)
}
```












