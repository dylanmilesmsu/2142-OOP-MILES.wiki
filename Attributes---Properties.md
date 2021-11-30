Attributes are a newer c++ feature that allows programmers (or commonly compilers) to define attributes to data members, which can help in optimization or error messages. Properties are simply an easier way of defining getters and setters for a variable, but this feature isn't natively available in C++. In c++, the programmer must manually write a getter and setter function. For example:

``private: `
 	`int x; `
`public: `
 
 	`int getX()`

 	`{`

  		`return x;`

  	`}`

   	`void setX(int value) `

   	`{`

   		`x = value;`

        `}``

Source: [https://www.codeproject.com/articles/118921/c-properties](https://www.codeproject.com/articles/118921/c-properties)