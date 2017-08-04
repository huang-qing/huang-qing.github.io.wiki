# RxJS

[reactive官网](http://reactivex.io/languages.html)

[RxJS官网](http://reactivex.io/rxjs/)

[RxJS github](https://github.com/ReactiveX/rxjs)

[jsfiddle](https://jsfiddle.net/me5ofcr0/9/)


## BOOK

[RxJS in Action](https://www.manning.com/books/rxjs-in-action)

## Rx

RxJS是结合了观察者模式，迭代器模式和函数式编程优点的产物。

RP 是针对异步数据流的编程。

基于流的概念，RP赋予了你一系列神奇的函数工具集，使用他们可以合并、创建、过滤这些流。 一个流或者一系列流可以作为另一个流的输入。你可以 合并 两个流，从一堆流中 过滤 你真正感兴趣的那一些，将值从一个流 映射 到另一个流.

流是包含了有时序，正在进行事件的序列，可以发射(emmit)值(某种类型)、错误、完成信号。流在包含按钮的浏览器窗口被关闭时发出完成信号。

我们异步地捕获发射的事件，定义一系列函数在值被发射后，在错误被发射后，在完成信号被发射后执行。有时，我们忽略对错误，完成信号地处理，仅仅关注对值的处理。对流进行监听，通常称为订阅，处理流的函数是观测者，流是被观测的主体。这就是观测者设计模式。

### Promises

ES6中引入了Promises来解决回调地狱问题。promise代表了异步程序，并在未来某个时刻完成。使用细节请谷歌百度。然而promise也有自身的缺点：

+ 数据源产生多个值，比如鼠标移动事情或者文件系统的字节流；
+ 没有失败重试的机制；
+ 没有取消机制；

### RxJS可以解决的问题

+ 我们知道传统的for，while对循环体中的异步程序是无法感知的，或者说，它们不会等待异步程序执行完毕再进入下一轮循环。

+ 错误处理是任何程序都要解决的问题，本身就已很复杂的回调函数中再嵌入try/catch块吗？如果还想加入重试机制呢？
+ 商业逻辑内嵌在回调函数中，可读性差，复杂度高。现如今流行的组件化编程，即可重用，又可解耦，还方便测试；
+ 闭包是强大的，过度地使用闭包将导致我们不得不谨慎地审视变量的作用域以及其值。再加上共享变量带来的副作用，+ 混杂在if/else条件语句和for循环中，每天都会有修不完的bug；
+ 根据事件或耗时操作无响应的时间进行取消操作；
+ 自己实现throttling和debouncing是很困难的(二者区别见http://www.jianshu.com/p/e91775195608)
+ 众所周知的事件监听带来的内存泄露问题；

RxJS可以优雅地替代callback，或者基于promises的任何第三方库，使我们可以使用一个编程模型来对待任何数据源(除了远程http请求，Node.js中的Event Emitter也使用的是回调机制)。也就是说，我们可以用RxJS来处理读取文件，http请求，鼠标点击，鼠标移动这些事件。

### RxJS中的组件

+ 生产者：在RxJS中的生产者叫做`Observables`。Observables负责推送事件，但不处理事件；

+ 消费者：在RxJS中的消费者叫做`Observer`。

+ 管道：在RxJS中，管道中的一个一个函数叫做observable operators，简称`operators`。

+ 时间：我们知道异步程序不容易处理的背后实质就是时间问题，RxJS是面向异步编程的解决方案，因此时间遍布于RxJS中的每一个角落。目前为止，我们只需要了解时间在RxJS中不是恒定的，产生事件的快慢与否取决于我们的需求。当然，RxJS给了我们解决方案。

### 响应式编程范式与其他编程范式

面向对象编程以状态为中心，函数式编程以行为为中心，而响应式编程则需要我们把数据看做是改变并流动着的。RxJS可以很好的和其他范式配合起来使用。我们可以用面向对象范式来构建我们的模型，用函数式编程和响应式编程来构建行为和处理事件。

在面向对象编程中，状态是保存在变量或者集合对象里的。而响应式编程中的状态是短暂的、瞬间的，也就是说在Rx中是永远不保留状态的。

面向对象编程是典型的命令式编程，而响应式编程则鼓励我们写声明式的程序，也就是表达做什么，而不是表达怎么做。RxJS从函数式编程中借鉴了这一点。

[RxJS 教程](https://segmentfault.com/a/1190000004293922)

[RxJS 简书](http://www.jianshu.com/search?q=RxJS%E7%B3%BB%E5%88%97%E6%95%99%E7%A8%8B&page=1&type=note)

## Subject

[reactivex:subject](http://reactivex.io/documentation/subject.html)

在RxJS中，Subject是一类特殊的Observable，它可以向多个Observer多路推送数值。普通的Observable并不具备多路推送的能力（每一个Observer都有自己独立的执行环境），而Subject可以共享一个执行环境。

通过Subject将普通的Observable单路推送转换为多路推送。这说明了**Subject的作用：作为单路Observable转变为多路Observable的桥梁**。

**每一个Subject都是一个Observable（可观察对象）** 对于一个Subject，你可以订阅（subscribe）它，Observer会和往常一样接收到数据。从Observer的视角看，它并不能区分自己的执行环境是普通Observable的单路推送还是基于Subject的多路推送。

Subject的内部实现中，并不会在被订阅（subscribe）后创建新的执行环境。它仅仅会把新的Observer注册在由它本身维护的Observer列表中，这和其他语言、库中的addListener机制类似。

**每一个Subject也可以作为Observer（观察者）** Subject同样也是一个由next(v)，error(e)，和 complete()这些方法组成的对象。调用next(theValue)方法后，Subject会向所有已经在其上注册的Observer多路推送theValue。

下面的例子中，我们在Subject上注册了两个Observer，并且多路推送了一些数值：

```javascript
var subject = new Rx.Subject();

subject.subscribe({
  next: (v) => console.log('observerA: ' + v)
});
subject.subscribe({
  next: (v) => console.log('observerB: ' + v)
});

subject.next(1);
subject.next(2);
```

控制台输出结果如下：

```
observerA: 1
observerB: 1
observerA: 2
observerB: 2
```

既然Subject是一个Observer，你可以把它作为subscribe（订阅）普通Observable时的参数，如下面例子所示：

```javascript
var subject = new Rx.Subject();

subject.subscribe({
  next: (v) => console.log('observerA: ' + v)
});
subject.subscribe({
  next: (v) => console.log('observerB: ' + v)
});

var observable = Rx.Observable.from([1, 2, 3]);

observable.subscribe(subject); // 你可以传递Subject来订阅observable
```

执行后结果如下：

```
observerA: 1
observerB: 1
observerA: 2
observerB: 2
observerA: 3
observerB: 3
```

还有几种特殊的`Subject` 类型，分别是`BehaviorSubject`，`ReplaySubject`，和 `AsyncSubject`

### BehaviorSubject

`BehaviorSubject`是Subject的一个衍生类，具有“最新的值”的概念。它总是保存最近向数据消费者发送的值，当一个Observer订阅后，它会即刻从BehaviorSubject收到“最新的值”。

### ReplaySubject

`ReplaySubject` 如同于BehaviorSubject是 Subject 的子类。通过 ReplaySubject可以向新的订阅者推送旧数值，就像一个录像机ReplaySubject可以记录Observable的一部分状态（过去时间内推送的值）。

一个ReplaySubject可以记录Observable执行过程中推送的多个值，并向新的订阅者回放它们。

### AsyncSubject

`AsyncSubject`是Subject的另外一个衍生类，Observable仅会在执行完成后，推送执行环境中的最后一个值。

AsyncSubject 与 last() 操作符相似，等待完成通知后推送执行过程的最后一个值。

[RxJava 第二篇 - Subject使用及示例](http://www.jianshu.com/p/1257c8ba7c0c)

[RxJS 核心概念之Subject](https://segmentfault.com/a/1190000005069851)

## Operators

[reactivex:operators](http://reactivex.io/documentation/operators.html)

[rxjs-china:快速查找操作器](http://rxjs-china.org/_book/)

[buctwbzs.gitbooks.io operators](https://buctwbzs.gitbooks.io/rxjs/content/operators.html)

[learnrxjs operators](https://www.learnrxjs.io/operators/)

**Combination Operators**

+ combineAll
+ combineLatest :star:
+ concat :star:
+ concatAll
+ forkJoin
+ merge :star:
+ mergeAll
+ pairwise
+ race
+ startWith :star:
+ withLatestFrom :star:
+ zip

**Conditional Operators**

+ defaultIfEmpty
+ every

**Creation Operators**

+ create
+ empty
+ from :star:
+ fromEvent
+ fromPromise :star:
+ interval
+ of :star:
+ range
+ throw
+ timer

**Error Handling Operators**

+ catch :star:
+ retry
+ retryWhen

**Multicasting Operators**

+ publish
+ multicast
+ share :star:

**Filtering Operators**

+ debounce
+ debounceTime :star:
+ distinctUntilChanged :star:
+ filter :star:
+ first
+ ignoreElements
+ last
+ sample
+ single
+ skip
+ kipUntil
+ skipWhile
+ take :star:
+ takeUntil :star:
+ takeWhile
+ throttle
+ throttleTime

**Transformation Operators**

+ buffer
+ bufferCount
+ bufferTime :star:
+ bufferToggle
+ bufferWhen
+ concatMap :star:
+ concatMapTo
+ expand
+ groupBy
+ map :star:
+ mapTo
+ mergeMap :star:
+ partition
+ pluck
+ scan :star:
+ switchMap :star:
+ window
+ windowCount
+ windowTime
+ windowToggle
+ windowWhen

**Utility Operators**

+ do :star:
+ delay
+ delayWhen
+ dematerialize
+ let
+ materialize
+ observeOn
+ toPromise

### STATIC OPERATORS

`bindCallback`:将一个回调函数API转化为一个能返回一个Observable的函数

```javascript
public static bindCallback(func: function, selector: function, scheduler: Scheduler): function(...params: *): Observable
```

```javascript
// Convert jQuery's getJSON to an Observable API
// Suppose we have jQuery.getJSON('/my/url', callback)
var getJSONAsObservable = Rx.Observable.bindCallback(jQuery.getJSON);
var result = getJSONAsObservable('/my/url');
result.subscribe(x => console.log(x), e => console.error(e));
```

`bindNodeCallback`:将一个NodeJS风格的回调函数API转化为一个能返回可观察对象的函数.基本等同于bindCallback,不同的是作为输入函数的参数的回调函数要有error参数：callback(erro,result).

```javascript
public static bindNodeCallback(func: function, selector: function, scheduler: Scheduler): function(...params: *): Observable
```

```javascript
import * as fs from 'fs';
var readFileAsObservable = Rx.Observable.bindNodeCallback(fs.readFile);
var result = readFileAsObservable('./roadNames.txt', 'utf8');
result.subscribe(x => console.log(x), e => console.error(e));
```

`combineLatest`:组合多个Observable产生一个新的Observable，其发射的值根据其每个输入Observable的最新值计算.

![combineLatest](./images/rxjs/combineLatest.png)

```javascript
public static combineLatest(observable1: Observable, observable2: Observable, project: function, scheduler: Scheduler): Observable
```

```javascript
// Dynamically calculate the Body-Mass Index from an Observable of weight and one for height
var weight = Rx.Observable.of(70, 72, 76, 79, 75);
var height = Rx.Observable.of(1.76, 1.77, 1.78);
var bmi = Rx.Observable.combineLatest(weight, height, (w, h) => w / (h * h));
bmi.subscribe(x => console.log('BMI is ' + x));
```

`concat`:产生一个Observable，它取作为参数的Observable发射的每个值，并顺序(基于作为输入的可观察对象的顺序)发出所有值

```javascript
public static concat(input1: Observable, input2: Observable, scheduler: Scheduler): Observable
```

```javascript
// Concatenate a timer counting from 0 to 3 with a synchronous sequence from 1 to 10
var timer = Rx.Observable.interval(1000).take(4);
var sequence = Rx.Observable.range(1, 10);
var result = Rx.Observable.concat(timer, sequence);
result.subscribe(x => console.log(x));
```

`create`:创建一个新的Observable，当被订阅时，它将执行指定的函数

create将subscribe函数转换为实际的Observable。 这相当于调用Observable构造函数。 编写subscribe函数，使其作为一个Observable：它应该调用订阅者的next，error和complate方法,遵循Observable约束；良好的Observable必须调用Subscriber的complate方法一次或其error方法一次，然后再不会调用之后的next。

大多数时候，您不需要使用create，因为现有的创建操作符（以及实例组合运算符）允许您为大多数用例创建一个Observable。 但是，create是低级的，并且能够创建任何Observable。

```javascript
public static create(subscribe: function(subscriber: Subscriber): TeardownLogic): Observable
```

```javascript
var result = Rx.Observable.create(function (subscriber) {
  subscriber.next(Math.random());
  subscriber.next(Math.random());
  subscriber.next(Math.random());
  subscriber.complete();
});
result.subscribe(x => console.log(x));
```

`defer`:参数为一个Observable工厂函数，当被订阅时工厂函数被调用产生一个可观察对象。 以惰性的方式产生一个Observable,也就是说，当被订阅的时候才会产生

```javascript
public static defer(observableFactory: function(): Observable | Promise): Observable
```

```javascript
var clicksOrInterval = Rx.Observable.defer(function () {
  if (Math.random() > 0.5) {
    return Rx.Observable.fromEvent(document, 'click');
  } else {
    return Rx.Observable.interval(1000);
  }
});
clicksOrInterval.subscribe(x => console.log(x));
```

`empty`:创建一个不发射任何值的Observable,它只会发射一个complate通知

```javascript
public static empty(scheduler: Scheduler): Observable
```

```javascript
//Emit the number 7, then complete.
var result = Rx.Observable.empty().startWith(7);
result.subscribe(x => console.log(x));

//Map and flatten only odd numbers to the sequence 'a', 'b', 'c
var interval = Rx.Observable.interval(1000);
var result = interval.mergeMap(x =>
  x % 2 === 1 ? Rx.Observable.of('a', 'b', 'c') : Rx.Observable.empty()
);
result.subscribe(x => console.log(x));
```

`forkJoin`: 并行运行所有可观察序列并收集其最后的元素

```javascript
Rx.Observable.forkJoin(...args [resultSelector])
```

```javascript
/* Using observables */
var source = Rx.Observable.forkJoin(
    Rx.Observable.of(42),
    Rx.Observable.range(0, 10),
    Rx.Observable.from([1,2,3])
);

var subscription = source.subscribe(
  x => console.log(`onNext: ${x}`),
  e => console.log(`onError: ${e}`),
  () => console.log('onCompleted'));

// => Next: [42, 9, 3]
// => Completed
```

`from`:将一个数组、类数组(字符串也可以)，Promise、可迭代对象，类可观察对象、转化为一个Observable

```javascript
public static from(ish: ObservableInput<T>, scheduler: Scheduler): Observable<T>
```

```javascript
// 数组=>Observable
var array = [10, 20, 30];
var result = Rx.Observable.from(array);
result.subscribe(x => console.log(x));
```

`fromEvent`:将一个元素上的事件转化为一个Observable

```javascript
Rx.Observable.fromEvent(element, eventName, [selector])
```

```javascript
var clicks = Rx.Observable.fromEvent(document, 'click');
clicks.subscribe(x => console.log(x));
```

```javascript
var input = $('#input');

var source = Rx.Observable.fromEvent(input, 'click');

var subscription = source.subscribe(
    function (x) {
        console.log('Next: Clicked!');
    },
    function (err) {
        console.log('Error: ' + err);   
    },
    function () {
        console.log('Completed');   
    });

input.trigger('click');

// => Next: Clicked!
```

`fromEventPattern`:通过使用addHandler和removeHandler函数添加和删除处理程序。 当输出Observable被订阅时，addHandler被调用，并且当订阅被取消订阅时调用removeHandler。

```javascript
Rx.Observable.fromEventPattern(addHandler, [removeHandler], [selector])
```

```javascript
function addClickHandler(handler) {
  document.addEventListener('click', handler);
}

function removeClickHandler(handler) {
  document.removeEventListener('click', handler);
}

var clicks = Rx.Observable.fromEventPattern(
  addClickHandler,
  removeClickHandler
);
clicks.subscribe(x => console.log(x));
```

`fromPromise`:转化一个Promise为一个Obseervable

```javascript
public static fromPromise(promise: Promise<T>, scheduler: Scheduler): Observable<T>
```

```javascript
//convert the Promise returned by Fetch to an Observable

var result = Rx.Observable.fromPromise(fetch('http://myserver.com/'));
result.subscribe(x => console.log(x), e => console.error(e));
```

`interval`:返回一个以周期性的、递增的方式发射值的Observable

```javascript
public static interval(period: number, scheduler: Scheduler): Observable
```

```javascript
var numbers = Rx.Observable.interval(1000);
numbers.subscribe(x => console.log(x));
```

`of`:创建一个Observable，发射指定参数的值，一个接一个，最后发出complate

```javascript
public static of (values:...T,scheduler:Scheduler):Observable
```

```javascript
// Emit 1, 2, 3, then 'a', 'b', 'c', then start ticking every second.
var numbers = Rx.Observable.of(1, 2, 3);
var letters = Rx.Observable.of('a', 'b', 'c');
var interval = Rx.Observable.interval(1000);
var result = numbers.concat(letters).concat(interval);
result.subscribe(x => console.log(x));
```

`merge`:创建一个发射所有被合并的observable所发射的值

![merge](./images/rxjs/merge.png)

```javascript
public static merage(observable:...Observable,conurrent:number,scheduler:Schedule):Observable
```

```javascript
//Merge together 3 Observables, but only 2 run concurrently
//先运行timer1,timer2,执行完毕之后再执行timer3

var timer1 = Rx.Observable.interval(1000).take(10);
var timer2 = Rx.Observable.interval(2000).take(6);
var timer3 = Rx.Observable.interval(500).take(10);
var concurrent = 2; // the argument
var merged = Rx.Observable.merge(timer1, timer2, timer3, concurrent);
merged.subscribe(x => console.log(x));
```

`never`: 创建一个不发射任何值的Observable

```javascript
public static never():Observable
```

```javascript
function info() {
  console.log('Will not be called');
}
var result = Rx.Observable.never().startWith(7);
result.subscribe(x => console.log(x), info, info);
```


`range`: 创建发射一个数字序列的observable

```javascript
public static range(start:number,count:number,scheduler:Scheduler):Observable
```

```javascript
var numbers = Rx.Observable.range(1, 10);
numbers.subscribe(x => console.log(x));
```

`toAsync`:将函数转换为异步函数。 生成的异步函数的每次调用都会导致调用指定调度程序上的原始同步函数

```javascript
Rx.Observable.toAsync(function:Function,[scheduler],[context]):Function
```

```javascript
var func = Rx.Observable.toAsync(function (x, y) {
    return x + y;
});

// Execute function with 3 and 4
var source = func(3, 4);

var subscription = source.subscribe(
    function (x) {
        console.log('Next: ' + x);
    },
    function (err) {
        console.log('Error: ' + err);   
    },
    function () {
        console.log('Completed');   
    });

// => Next: 7
// => Completed
```

`throw`:创建一个只发出error通知的Observable。

```javascript
public static throw(error:any,scheduler:Scheduler):Observable
```

```javascript
var result = Rx.Observable.throw(new Error('oops!')).startWith(7);
result.subscribe(x => console.log(x), e => console.error(e));
```

`timer`:Creates an Observable that starts emitting after an initialDelay and emits ever increasing numbers after each period of time thereafter.

```javascript
public static timer(initialDelay: number | Date, period: number, scheduler: Scheduler): Observable
```

```javascript
//Emits ascending numbers, one every second (1000ms), starting after 3 seconds
var numbers = Rx.Observable.timer(3000, 1000);
numbers.subscribe(x => console.log(x));
```

`webSocket`:Wrapper around the w3c-compatible WebSocket object provided by the browser.

```javascript
public static webSocket(urlConfigOrSource: string | WebSocketSubjectConfig): WebSocketSubject
```

```javascript
let subject = Observable.webSocket('ws://localhost:8081');
subject.subscribe(
   (msg) => console.log('message received: ' + msg),
   (err) => console.log(err),
   () => console.log('complete')
 );
subject.next(JSON.stringify({ op: 'hello' }));
```

``:Combines multiple Observables to create an Observable whose values are calculated from the values, in order, of each of its input Observables.

If the latest parameter is a function, this function is used to compute the created value from the input values. Otherwise, an array of the input values is returned.

```javascript
public static zip(observables: *): Observable<R>
```

```javascript
//Combine age and name from different sources

let age$ = Rx.Observable.of(27, 25, 29);
let name$ = Rx.Observable.of('Foo', 'Bar', 'Beer');
let isDev$ = Rx.Observable.of(true, true, false);

Rx.Observable.zip(age$,
         name$,
         isDev$,
         (age, name, isDev) => ({ age, name, isDev })).subscribe(x => console.log(x));

// outputs
// { age: 27, name: 'Foo', isDev: true }
// { age: 25, name: 'Bar', isDev: true }
// { age: 29, name: 'Beer', isDev: false }
```

### INSTANCE OPERATORS
