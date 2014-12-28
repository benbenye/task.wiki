# Array.prototype.filter()
利用所有通过函数测试的元素创建一个新的数组，并返回。
   `arr.filter(callback[,thisArg])` 
## 描述
filter为所有数组的元素调用callback，并且利用所有满足callback的值组成一个新的数组并且返回。<br>
在调用 filter 之后被添加到数组中的元素不会被 filter 遍历到。如果已经存在的元素被改变了，则他们传入 callback 的值是 filter 遍历到它们那一刻的值。被删除或从来未被赋值的元素不会被遍历到。
## 示例
### 例子：筛选排除掉所有的小值

下例使用 filter 创建了一个新数组，该数组的元素由原数组中值大于 10 的元素组成。

`function isBigEnough(element) {`<br>
    `return element >= 10;`<br>
`}`<br>
`var filtered = [12, 5, 8, 130, 44].filter(isBigEnough);`<br>
`// filtered is [12, 130, 44]`<br>