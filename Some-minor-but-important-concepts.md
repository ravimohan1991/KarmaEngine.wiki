## Const reference ```auto```
Consider [this](https://github.com/ravimohan1991/KarmaEngine/blob/7b178862efbb378cd3a3638bf94f9c57167f44d4/Karma/src/Platform/OpenGL/OpenGLVertexArray.cpp#L66) line of code which says
```C++
auto layout = vertexBuffer->GetLayout();
```
where ```GetLayout()``` has the signature (written [here](https://github.com/ravimohan1991/KarmaEngine/blob/7b178862efbb378cd3a3638bf94f9c57167f44d4/Karma/src/Karma/Renderer/Buffer.h#L158))
```C++
virtual const BufferLayout& GetLayout() const = 0;
```
which means it returns constant reference to ```BufferLayout```. 

Now consider the definition were we are interested in const-referencing the ```layout``` variable
```C++
const auto& layout = vertexBuffer->GetLayout();
```
This definition generates the following compile error for [this](https://github.com/ravimohan1991/KarmaEngine/blob/7b178862efbb378cd3a3638bf94f9c57167f44d4/Karma/src/Platform/OpenGL/OpenGLVertexArray.cpp#L67) line of code

```
Error	C2662	'std::_Vector_iterator<std::_Vector_val<std::_Simple_types<_Ty>>> Karma::BufferLayout::begin(void)': cannot convert 'this' pointer from 'const Karma::BufferLayout' to 'Karma::BufferLayout &'	Karma	c:\users\the_cowboy\desktop\karmaengine\karma\src\platform\opengl\openglvertexarray.cpp	62
Error	C3536	'<begin>$L0': cannot be used before it is initialized	Karma	c:\users\the_cowboy\desktop\karmaengine\karma\src\platform\opengl\openglvertexarray.cpp	62	
Error	C3536	'<end>$L0': cannot be used before it is initialized	Karma	c:\users\the_cowboy\desktop\karmaengine\karma\src\platform\opengl\openglvertexarray.cpp	62	
```
According to [this](https://stackoverflow.com/questions/7138588/c11-auto-what-if-it-gets-a-constant-reference) if ```auto``` is not cons-referenced, a copy of the object is returned which is not what we want here. So what is the correct way to get it. The Cherno uses it [here](https://github.com/TheCherno/Hazel/blob/e8eef169e95dcc9c2c1c64310c74f1a3d6c20c7e/Hazel/src/Hazel/Application.cpp#L69) and his code seems to compile fine.

Turns out there was ```const_iterator``` definition missing in the ```BufferLayout``` class. So defining it [here](https://github.com/ravimohan1991/KarmaEngine/blob/4a810b4359068101d2a383ff3fee996e719fba0d/Karma/src/Karma/Renderer/Buffer.h#L130-L138)
```C++
std::vector<BufferElement>::const_iterator begin() const
{
	return m_Elements.begin();
}

std::vector<BufferElement>::const_iterator end() const
{
	return m_Elements.end();
}		
```
resolves the compile error.


## Keyword ```noexcept```
```C++
#include <iostream>
using namespace std;
void foo() noexcept     // see the noexcept specifier
{
    throw 42;
}
int main()
{
    try
    {
        foo();
    }
    catch(...)
    {
        cerr<<"exception caught\n";
    }
    return 0;
}
```
the message is (depending on compiler I think)
```
terminate called after throwing an instance of 'int'

This application has requested the Runtime to terminate it in an unusual way.
Please contact the application's support team for more information.
```

whereas without ```noexcept``` keyword, the function is able to throw the exception in usual way. _Personally_ I would like to imagine exceptions as un-expected behavior (not un-defined though which is a nuisance package of its own).  So the role is clear. Now, we need to understand why and where do we use that.

* it be a efficiency enhancing and optimizing functionality along with [exception safety](https://en.wikipedia.org/wiki/Exception_safety) maintaining feature.
* facilitating library interfacing and introducing transparency.

Scott has nice little expedition into the "pedanticism" of the keyword.  Read all about it [here](http://scottmeyers.blogspot.com/2014/03/declare-functions-noexcept-whenever.html).
