## Const reference ```auto```
Consider [this](https://github.com/ravimohan1991/KarmaEngine/blob/7b178862efbb378cd3a3638bf94f9c57167f44d4/Karma/src/Platform/OpenGL/OpenGLVertexArray.cpp#L66) line of code which says
```C++
auto layout = vertexBuffer->GetLayout();
```
where ```GetLayout()``` has the signature (written [here](https://github.com/ravimohan1991/KarmaEngine/blob/7b178862efbb378cd3a3638bf94f9c57167f44d4/Karma/src/Karma/Renderer/Buffer.h#L158))
```C++
virtual const BufferLayout& GetLayout() const = 0;
```
which means it returns constant reference to ```BufferLayout```. But the above definition generates the error

```
Error	C2662	'std::_Vector_iterator<std::_Vector_val<std::_Simple_types<_Ty>>> Karma::BufferLayout::begin(void)': cannot convert 'this' pointer from 'const Karma::BufferLayout' to 'Karma::BufferLayout &'	Karma	c:\users\the_cowboy\desktop\karmaengine\karma\src\platform\opengl\openglvertexarray.cpp	62
Error	C3536	'<begin>$L0': cannot be used before it is initialized	Karma	c:\users\the_cowboy\desktop\karmaengine\karma\src\platform\opengl\openglvertexarray.cpp	62	
Error	C3536	'<end>$L0': cannot be used before it is initialized	Karma	c:\users\the_cowboy\desktop\karmaengine\karma\src\platform\opengl\openglvertexarray.cpp	62	
```

More information on const reference ```auto``` is [here](https://stackoverflow.com/questions/7138588/c11-auto-what-if-it-gets-a-constant-reference)