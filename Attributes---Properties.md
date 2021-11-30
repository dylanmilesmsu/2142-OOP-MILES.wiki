Attributes are a newer c++ feature that allows programmers (or commonly compilers) to define attributes to data members, which can help in optimization or error messages. Properties are simply an easier way of defining getters and setters for a variable. For example:
`private int _x;
public int x
{
	get
	{
		return _x;
	}
	set
	{
		_x = value;
	}
}`

Source: [https://www.codeproject.com/articles/118921/c-properties](https://www.codeproject.com/articles/118921/c-properties)