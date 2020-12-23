
# 第一、定义变量  
let：相当于之前的var；不存在变量提升；不能重复定义变量  
const：常量，定义好了不能改变，定义后必须有值，不能后赋值，不能修改  
  
**esg:**  
****let****  
`1、if(true){  
 var a = 12  
}  
console.log(a)//12 `   
*注:*var定义的变量只在函数和全局里有作用域</br>  
2、if(true){  
 let a = 12  
}  
console.log(a)//a is not defined  
 
3、let a=12  
function fn(){  
  console.log(a)//12   
}  
fn()

4、let a=12  
function fn(){  
  console.log(a)// a is not defined  **TDZ(暂时性死区)**  
  let a=5  
}  
fn()

5、let a=12  
function fn(){  
  let a=5  
  console.log(a)//5  
}  
fn()

6、for(let i=0;i<10;i++){  
   let i='abc'  
   console.log(i)//3次abc  
}     
let 的变量不能重复定义，但是for循环的let是父级作用域，里面的let是子级作用域  
****let****  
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
# 第二、块级作用域
{}  
if(){}  
for(){}  
while(){}  
# 第三、解构赋值
1、let [a,b,c]=[12,6,0]  
console.log(a,b,c) // 12,6,0   
**注：**  
左右两边，结构格式必须保持一致   
2、let [a,[b,c]] = [12,[6,0]]  
console.log(a,b,c)//12,6,0   
3、let json = {  
 name:'job',  
 age:18,  
 job:'码农'  
}  
let {name,age,job} = json  
console.log(name,age,job) //job,18,码农  
//方法二  
let {name,age,job} = {  
  name:'job',  
 age:18,  
 job:'码农'  
}  
//方法三  
别名定义法  
let {name:a,age:b,job:c} = json  
 console.log(a,b,c) //job,18,码农  
4、给默认值  
let [a,b,c='默认值'] = ['aa','bb']  console.log(c) //默认值  
let [a,b,c] = ['aa','bb',undefined] console.log(c) //undefined  
let [a,b,c='默认值'] = ['aa','bb',undefined] console.log(c) //默认值  
let [a,b,c] = ['aa','bb',null] console.log(c) //null  
let [a,b,c='默认值'] = ['aa','bb',**null**] console.log(c) //null  
null和undefined的区别  
如果传的是null，代表有值，就不能用默认值了  
5、交换两个数的位置  
let a = 12  
let b = 5  
[a,b] = [b,a]
console.log(a,b) // 5,12  
6、应用  
function getpos(){  
 return{  
  left:10,  
  top:20  
 }  
}   
let {left,top:t} = getpos()  
console.log(left,t) //10，20  
//方法二  
function aa({a,b}){  
  console.log(a,b) //1,2  
}  
aa({a:1,b:2})  
//方法三默认值  
function aa({a,b='默认值'}){  
  console.log(a,b) //1,2  
}  
aa({a:1})    
# 第四、字符串模板  
``可以随意换行  
`${}`  
#### 字符串查找  
str.includes(要找的东西),返回值为true/false  
str.indexOf(要找的东西)，返回值为索引，找不到返回-1  
#### 字符串是否以谁开头  
str.startsWith(检测的内容)  
#### 字符串是否以谁结尾   
str.endsWith(检测的内容)    
#### 字符串重复  
str.repeat(次数)  
#### 填充字符串  
str.padStart(整个字符串的长度，填充的内容)  
str.padEnd(整个字符串的长度，填充的内容)  
let str='a'  
let padstr='xxx'  
console.log(str.padStart(str.length+padstr.length,padstr))  
# 第五、函数  
#### 默认参数  
1、function fn(a=‘欢迎’,b=‘mmr’){  
  console.log(a,b) //'welcome','牧马人'  
}  
fn('welcome','牧马人')  
2、function fn(a=‘欢迎’,b=‘mmr’){  
  console.log(a,b) //'welcome','mmr'  
}   
fn('welcome')  
3、function fn(a=‘欢迎’,b=‘mmr’){   
  console.log(a,b) //'welcome'    
}   
fn('welcome'，‘’)         
#### 函数的参数默认已经定义了，不能再用let,const定义      
1、function show(a='默认值'){  
  let a = 18  //错误  
  console.log(a) //报错  
}  
show()     

#### 扩展运算符、rest运算符  
"..."  既可以被展开，也可以被收回成数组  
1、let arr=['a','b','c']  
console.log(arr)//['a','b','c']  
**console.log(...arr) a,b,c  展开**  
2、funcition show(a,b,c,d,e){  
}  
show(1,2,3,4,5)  
3、funcition show(...a){  
  **console.log(a) //[1,2,3,4,5] 收回**  
}  
show(1,2,3,4,5)  
4、funcition show(...a){  
  console.log(a.sort()) //[1,2,5,8,9]   
}   
show(1,9,2,5,8)  
5、function show(a,b,...c){  
  console.log(a,b,c) //1,2,[3,4,5]  
}   
show(1,2,3,4,5)    
#### 箭头函数    
"=>"  左边是参数，右边是返回值    
1、function show(a,b){  
  return a+b  
}  
show(12,5)   
等同于  
**let show=(a,b)=>a+b**  
console.log(12,5)  
2、let show = (a,b)=>{ //这种写法常见  
  console.log(a+b)  
  return a+b  
}  
show()    
注意:   
1、this的问题，是定义函数所在的对象，不再是运行时所在的对象；  
2、没有arguments，用'...'  
3、不能当构造函数  
# 第六、数组  
#### for...of..  
1、let arr=['apple','banana','orange']   
for(let [key,val] of arr.entries()){  
   console.log(key,val) //0 apple...  
}     
#### Array.from  
具备length就可以转化为数组   
1、function show(){  
  let arr=Array.from(arguments)  
}    
show(1,2,3,4)    
2、let str = 'abcdef'  
let arr = Array.from(str)  
console.log(arr)  
3、let json = {  
  title:'abc',  
  age:18,  
  length:2  
}   
let arr = Array.from(json)  
console.log(arr)    
# 第七、对象  
 #### 简介语法  
1、let name='strive'  
   let age=18  
   let json={  
     name, //name:name,  
     age,   //age:age,  
     /*show:function(){  
       return this.name  
     }*/  不能使用箭头函数
     show(){return this.name}   
   }  
   console.log(json.show()) //strive     
 #### Object.is()用来比较两个值是否相等  
1、console.log(Object.is(NaN,NaN)) //true  
2、console.log(Object.is(+0,-0)) //false      
#### Object.assign() 可以用来复制一份对象；可以用来传默认参数；可以用了合并对象   
1、let json1={a:1}   
   let json2={b:2}  
   let json3={c:3}  
   let json4 = Object.assign({},json1,json2,json3) //{a:1,b:2,c:3}  
2、let json2={b:2,a:2}  
   let json4 = Object.assign({},json1,json2,json3) //{a:2,b:2,c:3} 后面对象覆盖前面的对象  
3、function ajax(option){  
      let default={  
         type:'get',  
         header:header,  
         data:{}  
       }  
      let newobj = Object.assign({},default,option)  
   }  
4、let arr=['apple','banana','orange']  
   let arr1 = Object.assign([],arr)  
   console.log(arr1)//['apple','banana','orange']  
   arr1.push('tomato')  
   console.log(arr1)//['apple','banana','orange','tomato']  
   console.log(arr)//['apple','banana','orange']  
5、const a = {  
     en: 'Bye',  
     de: 'Tschüss'  
   }  
   let b = Object.assign({}, a)  
   b.de = 'Ciao'  
   console.log(b.de) // Ciao  
   console.log(a.de) // Tschüss   
6、const obj1 = {a: {b: 1}};  
   const obj2 = Object.assign({}, obj1);  
   obj1.a.b = 2;  
   obj2.a.b // 2  
7、// 可以实现深拷贝  
   obj1 = { a: 0 , b: { c: 0}};   
   let obj3 = JSON.parse(JSON.stringify(obj1));  // 此时相当于重建了对象  
   obj1.a = 4;   
   obj1.b.c = 4;   
   console.log(JSON.stringify(obj3)); // { a: 0, b: { c: 0}}  
#### Object.keys()、Object.values()、Object.entries()  
1、let json={  
     a:1,  
     b:2,  
     c:3  
   }  
  for(let key of Object.keys(json)){  
     console.log(key) //a,b,c  
  }  
2、let {keys,values,entries} = Object  
   for(let key of keys(json)){  
      console.log(key) //a,b,c  
   }  
   for(let val of values(json)){  
      console.log(val) //1,2,3  
   }  
   for(let item of entries(json)){  
      console.log(item) //[a,1],[b,2],[c,3]  
   }  
   for(let [key,val] of entries(json)){  
      console.log(key,val) //a,1;b,2;c,3  
   }    
#### 对象扩展运算(...)    
1、let {a,b,...c} = {a:1,b:2,c:3,d:4}  
   console.log(a,b,c) //1,2,{c:3,d:4}  
2、let json={a:3,b:4}  
   let json2 = {...json}  
   console.log(json2) //{a:3,b:4}  
   delete json2.b  
   console.log(json2) //{a:3}  
   console.log(json) {a:3,b:4}     
# 第八、promise  承诺，许诺  
作用:解决异步回调问题  
传统方式：大部分用回调函数、事件  
1、ajax(url,{  
     ajax(url,{  
        ajax(url,{  
        })  
     })  
  })    
#### 语法  
    let promise = new Promise(function(resolve,reject){  
          resolve //成功时调用  
          reject  //失败时调用  
      })  
     promise.then(res=>{  
         //成功  
     }).catch(res=>{})    
#### Promise.resolve()、Promise.reject()  
Promise.resolve('aaa') 将现有的东西转化为Promise对象，resolve成功状态;    
Promise.reject('aaa')  将现有的东西转化为Promise对象，reject失败状态;  
1、Promise.resolve() === new Promise(resolve=>{})  
2、Promise.reject() === new Promise(reject=>{})     
#### Promise.all()  
把promise打包，扔到一个数组里，打包完后还是一个promise对象,必须确保所有的promise对象都是resolve成功转态  
1、let p1 = Promise.resolve('aaa')  
   let p2 = Promise.resolve('bbb')  
   let p3 = Promise.resolve('ccc')  
   Promise.all([p1,p2,p3]).then(res=>{}).catch(err=>{})     
#### Promise.race()
只要有一个promise是resolve成功转态，就返回  
# 第九、模块化  
一、如何定义模块  
export  
export { 别名  
 a as aaa,  
 b as banana,  
 c as cup  
}  
export default（用export default 定义，import 不用 {} 引入）  
二、如何使用  
import  可以是相对路径，也可以是绝对路径  
import {a as aaa, b as banana, c as cup} from 'main.js'  
import * as module from 'main.js'  
import 有提升效果（类似于变量提升）,会自动提升到顶部，首先执行  
# 第十、类(class)和继承  
