In [LayerStack.cpp](https://github.com/ravimohan1991/KarmaEngine/blob/9d669136e6a43ddcff8de446bdecfef04faec75a/Karma/src/Karma/LayerStack.cpp), the implementation of ```LayerStack::PopLayer``` (see [here](https://github.com/ravimohan1991/KarmaEngine/blob/9d669136e6a43ddcff8de446bdecfef04faec75a/Karma/src/Karma/LayerStack.cpp#L43-L51)) seems to generate memory leak. 
```C++
void LayerStack::PopLayer(Layer* layer)
{
	auto it = std::find(m_Layers.begin(), m_Layers.end(), layer);
	if (it != m_Layers.end())
	{
		m_Layers.erase(it);
		m_LayerInsert--;
	}
}
```
```m_Layers``` is a vector of Layer pointers (defined [here](https://github.com/ravimohan1991/KarmaEngine/blob/9d669136e6a43ddcff8de446bdecfef04faec75a/Karma/src/Karma/LayerStack.h#L31)). The method ```LayerStack::PopLayer``` is essentially removing the pointer to a particular layer, but the memory is never freed. 

In the destructor of ```LayerStack``` we [have](https://github.com/ravimohan1991/KarmaEngine/blob/9d669136e6a43ddcff8de446bdecfef04faec75a/Karma/src/Karma/LayerStack.cpp#L21-L27)
```C++
LayerStack::~LayerStack()
{
	for (auto layer : m_Layers)
	{
		delete layer;
	}
}
```
which frees the memory. But if ```LayerStack::PopLayer``` is used sometime before the destructor is executed (which is at the end of the program, see [here](https://github.com/ravimohan1991/KarmaEngine/blob/9d669136e6a43ddcff8de446bdecfef04faec75a/Karma/src/Karma/Application.h#L30)) then doesn't it indicate memory leak.

The Cherno mentions this briefly [here](https://youtu.be/_Kj6BSfM6P4?list=PLlrATfBNZ98dC-V-N3m0Go4deliWHPFwT&t=717) but I don't understand how that resolves the issue.

**Solution**: Somu mentions that it if a leak only if "no one has access to the pointer". The definition of the function seems to imply that whoever pops the layer should take the ownership and free the memory itself.

--------------------------------------------------------------------------------
Next for the input polling, The Cherno declares a singleton [here](https://youtu.be/yuhNj8yGDJQ?list=PLlrATfBNZ98dC-V-N3m0Go4deliWHPFwT&t=1336) by defining the static variable pointer as follows (look [here](https://github.com/ravimohan1991/KarmaEngine/blob/0ae65b4b379ad74e5e4dfb932ee1de8660453b57/Karma/src/Platform/Windows/WindowsInput.cpp#L7))
```C++
Input* Input::s_Instance = new WindowsInput();
```
but the memory is never freed.
So, for the time being, I am rectifying the memory leak by (if it really is a leak!) ([code](https://github.com/ravimohan1991/KarmaEngine/blob/0ae65b4b379ad74e5e4dfb932ee1de8660453b57/Karma/src/Karma/Input.h#L33-L40))
```C++
inline static void DeleteInstance()
{
	if (s_Instance)
	{
		delete s_Instance;
		KR_CORE_INFO("Deleted input singleton instance!");
	}
}
```
and calling the static function [here](https://github.com/ravimohan1991/KarmaEngine/blob/0ae65b4b379ad74e5e4dfb932ee1de8660453b57/Karma/src/Karma/Application.cpp#L18-L22)
```C++
Application::~Application()
{
	Input::DeleteInstance();
	s_Instance = nullptr;
}
```

-------------------------------------------------------
In class ```RenderCommand``` [this](https://github.com/ravimohan1991/KarmaEngine/blob/e78b106a4d401c528a89281bb3d1133257cfca81/Karma/src/Karma/Renderer/RenderCommand.cpp#L6) line
```C++
RendererAPI* RenderCommand::s_RendererAPI = new OpenGLRendererAPI();
```
generates a minor memory leak.

------------------------------------------------------------
In class ```WindowsWindow```, ```LinuxWindow``` and ```MacWindow``` the memory is allocated on heap [here](https://github.com/ravimohan1991/KarmaEngine/blob/eea1e64c222c38b56c9e183831712777a4420bbd/Karma/src/Platform/Windows/WindowsWindow.cpp#L53)
```C++
m_Context = new OpenGLContext(m_Window);
```
but never freed.