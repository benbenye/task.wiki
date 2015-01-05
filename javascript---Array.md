# Array.prototype.filter()
利用所有通过函数测试的元素创建一个新的数组，并返回。  
`arr.filter(callback[,thisArg]);`
## 描述
filter为所有数组的元素调用callback，并且利用所有满足callback的值组成一个新的数组并且返回。  
在调用 filter 之后被添加到数组中的元素不会被 filter 遍历到。如果已经存在的元素被改变了，则他们传入 callback 的值是 filter 遍历到它们那一刻的值。被删除或从来未被赋值的元素不会被遍历到。  
## 示例
### 例子：筛选排除掉所有的小值

下例使用 filter 创建了一个新数组，该数组的元素由原数组中值大于 10 的元素组成。
```javascript
     function isBigEnough(element) {     
        return element >= 10;  
     }  
     var filtered = [12, 5, 8, 130, 44].filter(isBigEnough);  
     // filtered is [12, 130, 44]  
```
# Array.prototype.reduce()
利用回调函数，从左到右按顺序累加，最后返回一个对象。  
`Array.reduce(callback[,initialValue])`  
## 描述
reduce 为数组中的每一个元素依次执行回调函数，不包括数组中被删除或从未被赋值的元素，接受四个参数：初始值（或者上一次回调函数的返回值），当前元素值，当前索引，调用 reduce 的数组。  
   
回调函数第一次执行时，previousValue 和 currentValue 可以是一个值，如果 initialValue 在调用 reduce 时被提供，那么第一个 previousValue 等于 initialValue ，并且currentValue 等于数组中的第一个值；如果initialValue 未被提供，那么previousValue 等于数组中的第一个值，currentValue等于数组中的第二个值。  
## 示例
### 例子1： 将数组所有项相加
```javascript
    [1,2,3,4].reduce(function(a,b){  
      return a+b; 
    },0); 
    // ==> 10  
```
### 例子2： 数组扁平化
```javascript
    [[1,2],[3,4],[5,6]].reduce(function(a,b){  
      return a.concat(b);
    });  
    // ==> [1,2,3,4,5,6]
```