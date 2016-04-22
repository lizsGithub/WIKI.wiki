**Boolean 值：`TRUE` 或 `FALSE`，不区分大小写。**

要将一个值强制转换成 boolean 类型，`(bool)` 或 `(boolean)`。

当转换为 boolean 时，以下值被认为是 `FALSE`：
+    Boolean 值 `FALSE` 本身
+    Integer 值 `0`
+    Float 值 `0.0`
+    空字符串，以及字符串 `"0"`
+    空数组
+    空对象 (仅 PHP 4.0 使用)
+    特殊类型 `NULL`，包括尚未赋值的变量
+    从空标记生成的 SimpleXML 对象

**其它所有值都被认为是 `TRUE`。**




