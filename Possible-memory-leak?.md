In [LayerStack.cpp](https://github.com/ravimohan1991/KarmaEngine/blob/9d669136e6a43ddcff8de446bdecfef04faec75a/Karma/src/Karma/LayerStack.cpp), the implementation of ```LayerStack::PopLayer``` (defined [here](https://github.com/ravimohan1991/KarmaEngine/blob/9d669136e6a43ddcff8de446bdecfef04faec75a/Karma/src/Karma/LayerStack.cpp#L43-L51)) seems to generate memory leak. 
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