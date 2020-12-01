
# 第一、定义变量  
let：相当于之前的var；不存在变量提升；不能重复定义变量  
const：常量，定义好了不能改变，定义后必须有值，不能后赋值，不能修改  
**esg:**  
1、const a = 12  
a = 5  
console.log(a) //报错不可被更改  
2、const arr=['a','b']  
arr.push('c')  
console.log(arr) //['a','b','c']对象的引用属性所以push是成功的  
3、const arr = Object.freeze(['a','b']) //对象的冻结功能  
arr.push('c')  
console.log(arr) //报错  
a不能被更改  
++下划线++
# 第二、块级作用域
{}  
if(){}  
for(){}  
while(){}  
++下划线++
# 第三、解构赋值