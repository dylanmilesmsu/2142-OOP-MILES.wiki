A method (or function) is a set of code to be executed, and in C++ will be defined within a class that can access and/or modify member variables within that class.
It's easier to understand with an example:

```c++
class example {
public:
Student() {}
void printCrap() {
   cout << "crap" << endl;
   cout << "i like cars" << endl;
   cout << "OOP FTW!" << endl;
}
};
```
in this case, `printCrap()` is a method (or function) defined inside `example`