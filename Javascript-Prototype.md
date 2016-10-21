[基于原型的JavaScript面向对象编程](http://www.maxzhang.com/2013/09/%E5%9F%BA%E4%BA%8E%E5%8E%9F%E5%9E%8B%E7%9A%84JavaScript%E9%9D%A2%E5%90%91%E5%AF%B9%E8%B1%A1%E7%BC%96%E7%A8%8B/)

#### 使用new操作符实例化对象的原型链
- **_proto是理解原型链的关键对象，每一个使用new操作符实例化的对象和函数对象都包含一个proto_属性，它是构造函数“prototype”属性的引用**，先看一段代码：
```javascript
function Foo() {}
var foo = new Foo();
alert(foo.__proto__ === F.prototype); // true，使用new运算符实例化对象的__proto__与构造函数Foo.prototype相等
```
通过上面这段代码，既可证明proto属性是构造函数“prototype”属性的引用。继续看一段代码：
```javascript
alert(Foo.prototype.__proto__ === Object.prototype); // true
```
为什么上面这段代码会输出true呢？因为Foo的“prototype”属性是一个对象，Foo.prototype是一个预创建的Object类型实例，所以也会包含一个proto属性，而所有Object类型实例的proto属性都会指向到Object.prototype，所以结果输出true。

到这里原型链的脉络就比较清晰了，由于Object.prototype的proto属性指向到null，所以，foo正确的原型链如下图：
![原型链](https://raw.github.com/maxzhang/maxzhang.github.com/master/articles/images/oop-2.png)
```javascript
```
Note： proto属性只有在chrome或firefox浏览器中才是公开允许访问。