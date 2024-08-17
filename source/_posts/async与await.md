---
title: async与await
date: 2022-10-29 11:11:39
tags: js
description: async与await的使用
---
# async与await
>
> ### async
>
> 作为一个关键字放在函数的前面，表示该函数是一个异步函数，意味着该函数的执行不会阻塞后面代码的执行  异步函数的调用跟普通函数一样



```javascript
async function timeout(){
    return "helloworld";
}
console.log(timeout());
console.log("我在异步函数后面，会先执行谁呢");
// Promise { 'helloworld' }
// 我在异步函数后面，会先执行谁呢
```

> 可以看出执行顺序还是函数先执行，但是函数的返回结果是一 个Promise对象，要获取Promise的返回值应该用then方法



```javascript
async function timeout(){
    return "helloworld";
}
timeout().then((result)=>{
    console.log(result);
});
console.log("我在异步函数后面，会先执行谁呢");

// 我在异步函数后面，会先执行谁呢
// helloworld
```

> 此时先输出的就是后面的一串文字，说明异步函数的执行没有阻塞后面的代码执行，`async`的内部实现原理就是如果该函数中有一个返回值，当调用该函数时，默认会在内部调用`Promise.solve()` 方法把它转化成一个`Promise` 对象作为返回，若函数内部抛出错误，则调用`Promise.reject()`返回一个`Promise` 对象



```javascript
async function timeout1(flag){
    if(flag){
        return "hello world";
    }else{
        throw new Error("error!!");
    }
}

console.log(timeout1(true));
console.log(timeout1(false));
// Promise {<resolved>: "hello world"}
// Promise {<rejected>: Error: error!!...}
```

> 既然`async`返回的是一个`Promise` 对象，那么`Promise` 的所有用法他都可以用，如`Promise.catch`捕获异常等

> ### await
>
> `await`即等待，用于等待一个`Promise`对象。它只能在异步函数 `async function`中使用，否则会报错
>  它的返回值不是`Promise`对象而是`Promise`对象处理之后的结果
>  `await`表达式会暂停当前 `async function`的执行，等待`Promise` 处理完成。若 `Promise` 正常处理`(fulfilled)`，其回调的`resolve`函数参数作为 `await` 表达式的值，继续执行 `async function`，若 `Promise` 处理异常`(rejected)`，`await` 表达式会把 `Promise` 的异常原因抛出。​如果 `await` 操作符后的表达式的值不是一个 `Promise`，那么该值将被转换为一个已正常处理的 `Promise`。

> 与Promise对比
>  1、不再需要多层.then方法
>  假设一个业务分很多步骤完成，并且每个步骤都是异步，依赖上一个步骤的结果。



```javascript
function takeLongTime(n) {
    return new Promise(resolve => {
        setTimeout(() => resolve(n + 200), n);
    });
}

function step1(n) {
    console.log(`step1 with ${n}`);
    return takeLongTime(n);
}

function step2(n) {
    console.log(`step2 with ${n}`);
    return takeLongTime(n);
}

function step3(n) {
    console.log(`step3 with ${n}`);
    return takeLongTime(n);
}

// Promise方式
function doIt() {
    console.time("doIt");
    const time1 = 300;
    step1(time1)
        .then(time2 => step2(time2))
        .then(time3 => step3(time3))
        .then(result => {
            console.log(`result is ${result}`);
            console.timeEnd("doIt");
        });
}

doIt();

// async await方式
async function doIt() {
    console.time("doIt");
    const time1 = 300;
    const time2 = await step1(time1);
    const time3 = await step2(time2);
    const result = await step3(time3);
    console.log(`result is ${result}`);
    console.timeEnd("doIt");
}
doIt();
```

> 2、可以对Promise进行并行处理



作者：没了提心吊胆的稗子
链接：https://www.jianshu.com/p/fb1da22f335d
来源：简书
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。