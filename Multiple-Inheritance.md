Multiple inheritance is where a child class [inherits](./Inheritance) from two or more parent classes. 
example:
```c++
class A {};
class B {};
class C: public A, public B {}; // this class uses multiple inheritance to inherit from A and B
```