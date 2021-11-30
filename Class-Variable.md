Class variables are also known as Static Variables. They are declared similarly to 'normal' instance variables, however the static keyword makes it to where one variable is shared by all instances of the class. Instead of accessing this variable by an instance of a class, you use a namespace operator. 
Example:

```class Example {
public:
static string exstring;
};
std::cout << Example::exstring << endl;```