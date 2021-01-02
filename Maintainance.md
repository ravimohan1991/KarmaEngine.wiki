GLFW window shutdown is not being handled properly. For instance in the ```ShutDown()``` routine [here](https://github.com/ravimohan1991/KarmaEngine/blob/c840c19f2571ee77d95964ef3cdc0b9c610d33a3/Karma/src/Platform/Windows/WindowsWindow.cpp#L165-L168)
```C++
void WindowsWindow::ShutDown()
{
	glfwDestroyWindow(m_Window);
}
```
the GLFW method ```glfwTerminate()``` is not called and [this](https://vulkan-tutorial.com/en/Development_environment) example shows it should. The changes need to be implemented in Linux and Mac windows as well

------------------------------------------------------------------

The access specifier [here](https://github.com/ravimohan1991/KarmaEngine/blob/c840c19f2571ee77d95964ef3cdc0b9c610d33a3/Karma/src/Karma/Renderer/RendererAPI.h#L26-L27) should be private. 