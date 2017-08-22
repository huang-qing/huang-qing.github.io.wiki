# You Don't Know JS

## 第3章 对象

#### 对象定义

两种方式：声明（字面量）和构造

```javascript
var myObj={
    key:value
}
```

```javascript
var myObj=new Object();
myObj.key=value;
```

Javascript中共有六种主要类型：
+ string
+ number
+ boolean
+ null
+ undefined
+ object

Javacript中对象子类型（内置对象）：
+ String
+ Number
+ Boolean
+ Object
+ Function
+ Array
+ Date
+ RegExp
+ Error

```javascript
var strPrimitive = "I am a string";
typeof strPrimitive; // "string"
strPrimitive instanceof String; // false

var strObject = new String( "I am a string" );
typeof strObject; // "object"
strObject instanceof String; // true

// 在必要时语言会自动把字符串字面量转换成一个String 对象
// 检查sub-type 对象
Object.prototype.toString.call( strObject ); // [object String]
```

#### 内容访问

对象内容访问需要使用`.` 操作符或者`[]`操作符。`.a `语法通常被称为“属性访问”，`["a"]` 语法通常被称为“键访问”

#### 可计算属性名

ES6 增加了*可计算属性名*，可以在文字形式中使用`[]`包裹一个表达式来当作属性名：

```javascript
var prefix = "foo";

var myObject = {
[prefix + "bar"]:"hello",
[prefix + "baz"]: "world"
};

myObject["foobar"]; // hello
myObject["foobaz"]; // world
```
#### 复制

对于JSON 安全（也就是说可以被序列化为一个JSON 字符串并且可以根据这个字符串解析出一个结构和值完全一样的对象）的对象来说，有一种巧妙的复制方法：

```javascript
var newObj = JSON.parse( JSON.stringify( someObj ) );
```

#### `getOwnPropertyDescriptor`（属性描述符）:

从ES5 开始，所有的属性都具备了*属性描述符*:

```javascript
var myObject = {
    a:2
};

Object.getOwnPropertyDescriptor( myObject, "a" );
// {
// value: 2,
// writable: true,
// enumerable: true,
// configurable: true
// }
```

```javascript
Object.defineProperty( myObject, "a", {
    value: 2,
    writable: true,
    configurable: true,
    enumerable: true
} );
```

#### `preventExtensions`（禁止扩展）：

禁止一个对象添加新属性并且保留已有属性，使用`Object.preventExtensions(..)`.

```javascript
var myObject = {
    a:2
};
Object.preventExtensions( myObject );
```

#### `seal`（密封）：

`Object.seal(..)` 会创建一个“密封”的对象，这个方法实际上会在一个现有对象上调用`Object.preventExtensions(..)` 并把所有现有属性标记为`configurable:false`。

#### `freeze`（冻结）：

`Object.freeze(..)` 会创建一个冻结对象，这个方法实际上会在一个现有对象上调用`Object.seal(..)` 并把所有“数据访问”属性标记为`writable:false`，这样就无法修改它们的值。这个方法是你可以应用在对象上的级别最高的不可变性。

#### Getter和Setter:

```javascript
var myObject = {
    // 给 a 定义一个getter
    get a() {
    return this._a_;
    },
    // 给 a 定义一个setter
    set a(val) {
    this._a_ = val * 2;
    }
};
myObject.a = 2;
myObject.a; // 4
```

#### `hasOwnProperty`（存在性）

```javascript
var myObject = {
    a:2
};

//in 操作符会检查属性是否在对象及其[[Prototype]] 原型链中
("a" in myObject); // true
("b" in myObject); // false

//hasOwnProperty(..) 只会检查属性是否在myObject 对象中
myObject.hasOwnProperty( "a" ); // true
myObject.hasOwnProperty( "b" ); // false
```

#### `propertyIsEnumerable` `keys` `getOwnPropertyNames`:

`propertyIsEnumerable(..)` 会检查给定的属性名是否直接存在于对象中（而不是在原型链上）并且满足`enumerable:true`。

`Object.keys(..)` 会返回一个数组，包含所有可枚举属性

`Object.getOwnPropertyNames(..)`会返回一个数组，包含所有属性，无论它们是否可枚举。

```javascript
var myObject = { };
Object.defineProperty(myObject,"a",
// 让a 像普通属性一样可以枚举
{ enumerable: true, value: 2 });

Object.defineProperty(myObject,"b",
// 让b 不可枚举
{ enumerable: false, value: 3 });

myObject.propertyIsEnumerable( "a" ); // true
myObject.propertyIsEnumerable( "b" ); // false

Object.keys( myObject ); // ["a"]
Object.getOwnPropertyNames( myObject ); // ["a", "b"]
```

#### `for..in` 

`for..in` 循环可以用来遍历对象的可枚举属性列表

ES5 中增加了一些数组的辅助迭代器，包括`forEach(..)`、`every(..)` 和`some(..)`

#### `for..of`

ES6 增加了一种用来遍历数组的`for..of` 循环语法，直接遍历值而不是数组下标。

使用ES6 中的符号`Symbol.iterator` 来获取对象的`@@iterator` 内部属性

### 小结

+ JavaScript 中的对象有字面形式（比如`var a = { .. }`）和构造形式（比如`var a = new Array(..)`）。字面形式更常用，不过有时候构造形式可以提供更多选项。

+ 许多人都以为“JavaScript 中万物都是对象”，这是错误的。对象是6 个（或者是7 个，取决于你的观点）基础类型之一。对象有包括function 在内的子类型，不同子类型具有不同的行为，比如内部标签`[object Array]` 表示这是对象的子类型数组。

+ 对象就是`键/ 值`对的集合。可以通过`.propName` 或者`["propName"]` 语法来获取属性值。访问属性时，引擎实际上会调用内部的默认`[[Get]]` 操作（在设置属性值时是`[[Put]]`），`[[Get]]` 操作会检查对象本身是否包含这个属性，如果没找到的话还会查找`[[Prototype]]`链（参见第5 章）。

+ 属性的特性可以通过属性描述符来控制，比如`writable` 和`configurable`。此外，可以使用`Object.preventExtensions(..)`、`Object.seal(..)` 和`Object.freeze(..)` 来设置对象（及其属性）的不可变性级别。

+ 属性不一定包含值——它们可能是具备`getter/setter` 的“访问描述符”。此外，属性可以是可枚举或者不可枚举的，这决定了它们是否会出现在`for..in` 循环中。

+ 你可以使用ES6 的`for..of` 语法来遍历数据结构（数组、对象，等等）中的值，`for..of`会寻找内置或者自定义的`@@iterator` 对象并调用它的`next()` 方法来遍历数据值。