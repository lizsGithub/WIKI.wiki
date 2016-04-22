一个字符串就是由一系列的字符组成，其中每个字符等同于一个字节。这意味着 PHP 只能支持 256 的字符集，因此不支持 Unicode。
同访问数组元素一样，PHP支持下标法访问字符串。

一个字符串可以用 4 种方式表达：
+    单引号
+    双引号
+    heredoc 语法结构
+    nowdoc 语法结构

***

####    单引号
定义一个字符串最简单的方法是用单引号把它包围起来。

+    要表达一个单引号自身，需在单引号前面加上反斜杠`\`来转义
+    要表达一个反斜杠自身，则用两个反斜杠`\\`
+    其它任何方式的反斜杠都会当成反斜杠本身：也就是说如果想使用其它转义序列，例如`\r`或者`\n`，并不代表任何特殊含义，就单纯是这两个字符本身。
+    在单引号字符串中的变量和特殊字符的转义序列将不会被替换。

***

####    双引号
+    如果字符串包含在双引号中，PHP 将对一些特殊的字符进行解析：`\n`换行、`\r`回车、`\t`水平制表等等。
+    和单引号字符一样，转义任何其它字符(不是特殊字符)都会导致反斜杠被显示出来。
+    用双引号定义的字符串最重要的特征是变量会被解析。

***

####    Heredoc 结构
```
<<<标识符
字符串
标识符(;)
```
+    标识符，必须遵循 PHP 的规则：由字母数字和下划线组成，并且不能够以数字开头。
+    自 PHP 5.3 起，可以用双引号来声明起始标识符，`<<<"Identifier"`。
+    结束标识符这行，除了标识符，和可能有一个分号(;)外，不能够有其它的字符。也就是说，结束标识符必须在改行的第一列，不能够有缩进，后面的分号前后也不能够有任何空白和制表符。
+    结束标识符的分号，就是平常语句的分号，不是 Heredoc 结构特有的分号。当用 Heredoc 结构赋值给一个变量时，这条语句已经结束了，当然要在结束标识符后面添加一个分号。但是，用 Heredoc 结构给函数参数用来传递数据时，肯定是不能够有分号的。就像单双引号的字符串是否要加分号一样。
+    如果不遵守规则，导致结束标识符“不干净”，PHP 将认为它不是结束标识符而继续寻找。如果在文件结束前都没有找到一个正确的标识符，PHP 将会在最后一行产生一个解析错误。
+    Heredoc 结构就像是没有使用双引号的双引号字符串，变量将会被解析。
+    Heredoc 结构中的单引号和双引号不会被转义。
+    Heredoc 结构也可以用在函数参数中用来传递数据。
```
$name = "lizs";
$str = <<<Identifier
This is a heredoc string example!
The second line!
Hello, $name!
Hello, '$name'!
Hello, "$name"!
Identifier;
echo $str;
echo "\n";
var_dump(array(<<<Identifier
Hello, word!
Hi, $name!
Identifier
));
```
The above example will output:
```
This is a heredoc string example!
The second line!
Hello, lizs!
Hello, 'lizs'!
Hello, "lizs"!
array(1) {
  [0]=>
  string(16) "Hello, word!
Hi, lizs!"
}
```

***

####    Nowdoc 结构
```
<<<'Identifier'
string
Identifier(;)
```
+    自 PHP 5.3 起，加入了 nowdoc 结构。
+    Nowdoc 结构的起始标识符是用单引号括起来。
+    Nowdoc 结构类似单引号字符串，所以，nowdoc 结构中不进行解析操作。这种结构很适合用于嵌入 PHP 代码或者其它大段文本而不需对其中的特殊字符进行转义和解析。
+    Nowdoc 结构的其它一些书写规则和 Heredoc 结构一样
```
$name = 'lizs';
$str = <<<'Identifier'
This is a heredoc string example!
The second line!
Hello, $name!
Hello, '$name'!
Hello, "$name"!
Identifier;
echo $str;
var_dump(array(<<<'Identifier'
Hello, word!
Hi, $name!
Identifier
));
```
The above example will output:
```
This is a heredoc string example!
The second line!
Hello, $name!
Hello, '$name'!
Hello, "$name"!
array(1) {
  [0]=>
  string(23) "Hello, word!
Hi, $name!"
}
```

**因为，Heredoc 结构和 Nowdoc 结构对单引号和双引号不转义的特性，用 Heredoc 结构和 Nowdoc 结构来在 PHP 页面中嵌入 HTML 代码是非常爽的应用场景！**

***

####    变量解析
当字符串用双引号或 heredoc 结构定义时，其中的变量将会被解析。

这里共有两种语法规则：一种简单规则，一种复杂规则。

+    **简单规则：** 当 PHP 解析器遇到一个 `$` 时，它会和其它很多解析器一样，去组合尽量多的标识以形成一个合法的变量名。**可以用花括号来明确变量的界线。**
    ```
    $name = 'lizs';
    echo "Hello, $name!"; // Hello, lizs!
    echo "Hello, ${name}!"; // Hello, lizs!
    ```
简单的语法规则是最常用和最方便的，它可以用最少的代码在一个字符串中嵌入一个变量，array 的值，或一个 object 的属性。

+    **复杂(花括号)规则：** 复杂规则不是因为其语法复杂，而是因为它可以使用复杂的表达式。
任何具有字符串表达的标量变量，数组单元或者对象属性都可以使用此语法。只需简单地像在字符串以外的地方那样写表达式，然后用花括号把它括起来即可。由于`{`无法被转义，只有`$`紧挨着`{`时才会被识别。要表达字符串`{$`，可以用`{\$`。
    ```
$name = 'lizs';
echo "This is {$name}";    // Tis is lizs
echo "This is { $name}";     // Tis is { lizs}
// 只有通过花括号才能够在字符串内解析带引号的键名
$name0 = array( 'lizs' );
$name1 = array( 'key' => 'lizs' );
echo "This is $name[0]";
echo "This is ".$name1['key'];
echo "This is {$name['key']}";
// 当在字符串中使用多重数组时，一定要用括号将它括起来，不然它只识别第一层数组
$name3 = array(array(0, 1, 2), array('a', 'b'));
echo "This is $name3[1][0]"; // 等同于 echo "This is {$name3[1]}[0]"; 这里 $name3[1] 是数组，会出现警告。
echo "This is {$name3[1][0]}"; // This is a
// 也可以在字符串中用此语法通过变量来调用类的属性
class People {
        var $name = 'lizs';
}
$variable = 'name';
$info = array('name', 'sex', 'hometown');
$p1 = new People();
echo "This is $p1->name"; // This is lizs
echo "This is $p1->$name\n"; // Catchable fatal error: Object of class People could not be converted to string. 类的属性引用不用 $ 符号的，这里等同于 "This is {$p1}->{$name}"
echo "This is {$p1->name}\n"; // This is lizs
echo "This is {$p1->$variable}"; // This is lizs
echo "This is {$p1->$info[0]}"; // php.net 上的教程说可以，但是实践之后会出现警告：Array to string conversion 和 Undefined property: People::$array。可能是版本问题，所以为了安全起见，再加一个 {}
echo "This is {$p1->{$info[0]}}"; // This is lizs
    ```

***

####    转换成字符串
+    强制转换，`(string)` 或者 `strval()`
+    自动转换，在一个需要字符串的表达式中，会自动转换为 string。比如，在使用函数 `echo` 或 `print` 时，或在一个变量和一个 string 进行比较时。
+    一个 boolean 的 `ture` 被转换成 string 的 `"1"`；boolean 的 `false` 被转换成空字符串 `""`。
+    数组总是转换成字符串 `"Array"`，因此，`echo` 和 `print` 无法显示出该数组的内容。
+    对象 object 转换成字符串，在 PHP 4 中，被转换成 `"Object"；`自 PHP5 起，适当时可以使用 Magic Method `__toString()`。`__toString()` 方法用于一个 object 被当成字符串时应该怎么回应。例如，`echo $obj;` 应该显示些什么。此方法必须返回一个字符串，否则将发出一条 `E_RECOVERABLE_ERROR` 级别的致命错误。
+    `null` 总是被转换成空字符串，即什么都没有。
```
echo true; // 1
echo null; // 空字符串，什么都没有显示
```
**大部分的 PHP 值可以被转换成 string 来永久保持，这被称作串行化，可以用函数 `serialize()` 来实现，如将数组保存进数据库字段中就要先串行化，取出来的时候再反串行化就可以用了，`unserialize()`**

***

####    字符串转换为数值
+    字符串的开始部分决定了它的值。如果字符串以合法的数值开始，则使用该数值。否则，其值为 0。合法数值由可选的正负号，后面跟一个或多个数字(可能有小数点)，再跟可选的指数部分(由e或者E后面跟着一个或多个数字构成)。
```
$str1 = 1 + "hello!";
$str2 = 1 + "1hello!";
$str3 = 1 + "1.0hello!";
$str4 = 1 + "1ehello!";
$str5 = 1 + "1e2hello!";
var_dump($str1);
var_dump($str2);
var_dump($str3);
var_dump($str4);
var_dump($str5);
```
The above example will output:
```
int(1)
int(2)
float(2)
int(2)
float(101)
```










