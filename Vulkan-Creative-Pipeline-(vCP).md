[Vulkan](https://www.vulkan.org/) is a cross-platform 3D graphics API and graphics driver meant for Real Time rendering. The best feature, for me personally, is the degree of control provided with the _fortune_ of low-level programming tools which clears up the graphics rendering pipeline concept for enthusiasts and delivers major lesson for the uninitiated (who survive at the convenience of easy ```GL``` type function calls, not to say I'm not Glad, pun intended). Our friend [Cherno](https://youtu.be/bUUZ1iD9_e4) is a great propagator of the API who introduced me to Vulkan. But we gonna extend his legacy and put the concept of ```cross-platform``` to test with all the stress-tests known to tech-kind.

Along with the official [tutorial](https://vulkan-tutorial.com/) I have consulted Travis Vroman's videos and some off-mainstream videos. In context of Karm, we don't need to hook Vulkan as sole beneficiary but rather as any other regular library with enough fluidity of switching like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/RendererAPI.cpp#L5)
```C++

#include "RendererAPI.h"

namespace Karma
{
	RendererAPI::API RendererAPI::s_API = RendererAPI::API::OpenGL;
}
``` 
Here we see it is matter of single line to change the rendering API for Karma. Clearly I plan to implement Metal/DirectX in future. Remember we need a decoupled way of hooking the library for cross-platform reasons. This results in the following folder hierarchy generating enough basis for the abstraction we are striving for

```
KarmaEngine  
│
└───Karma
│   │
│   └───src
│   │   │
│   │   └───Karma
│   │   │   │
│   │   │   └───Animations
│   │   │   └───Events
│   │   │   └───Renderer
│   │   │   Input.h
│   │   │   Core.h
│   │   │   Log.h
│   │   │   ...
│   │   │
│   │   └───Platform
│   │   │
│   │   └───Linux
│   │   └───Mac
│   │   └───OpenGL
│   │   └───VUlkan
│   │   └───Windows
│   │        
│   │   Karma.h
│   │   ...
│   │
│   └───vendor 
│   │   │
│   │   └───assimp
│   │   └───Glad
│   │   └───GLFW
│   │   └───GLM
│   │   └───glslang
│   │   └───ImGui
│   │   └───spdlog
│   │   └───stb 
│   │   ...
│
└───Application
    │   
    └───src
    │   KarmaApp.cpp
    │   ...
    
```
 
The ```entities``` thus formed are equipped with the ability to hook with high specificity and moral values (minding own business and not interfering with others in any sense). Then it becomes my job to deal with the decisions, for instance, how much ground to cover with how much depth such as to maintain the overall harmony in Karma. At this point in time, the following flow-chart captures the essence of Karma
 
![Screenshot from 2022-07-02 07-52-59](https://user-images.githubusercontent.com/2173654/176983316-71d906fe-0337-4156-8d78-544d715f9ecf.png)

Clearly, Vulkan is part of Rendering Engine, which, is an abstraction that can be visualized as a magical (not mystic though) box with the following diagram

![image](https://user-images.githubusercontent.com/2173654/177258842-364cba19-c239-4d02-a081-4591953254f0.png)

The layer takes care of what platform we are running on and which rendering API we are rocking with. Then the concept of cross matching (within the scope of API-Platform support alliances) is obvious. Let me outline of the Rendering Engine (RE) functioning. In a typical Rendering loop, the following lines of code are a must

```C++
virtual void OnUpdate(float deltaTime) override
{
	Karma::RenderCommand::SetClearColor(/* Some Color */);
	
        Karma::RenderCommand::Clear();

	Karma::Renderer::BeginScene();
	
	/* Process materials and Bind Vertex Array. */
	
	Karma::Renderer::Submit(/* Some Vertex Array */);

	Karma::Renderer::EndScene();
}
```
Now we would want our APIs (Vulkan/OpenGL or whatever) to conform to these simple static function calls. That is where the RE magic comes in. No matter what the working philosophy of graphics API is, we need to channel that into a working set of routines such that the above ```OnUpdate``` function, called in the game loop, which can be identified with ```Karma's Rendering Handle``` in the flow chart, makes sense (works). Let me define and explain the actors of this play

* [Vertex Array](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/VertexArray.h): Can be imagined synonymous to a well behaved container of ```Mesh``` and ```Material``` (defined [here](https://github.com/ravimohan1991/KarmaEngine/wiki/Mega-Deep-Concepts)). Each API should have its corresponding instantiation of Vertex Array.

* [Render Command](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/RenderCommand.h): Is a static class with the rendering structure (curtsey [TheCherno](https://www.youtube.com/user/TheChernoProject)) and with the runtime-polymorphism responsibility to direct the calls to appropriate API (specified [here](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/RendererAPI.cpp#L5)).

* [Renderer](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/Renderer.h): A data-oriented static class containing the ```scene``` information (for instance camera) for relevant processing, and, rendering API information for Karma.

There is an entire [branch](https://github.com/ravimohan1991/KarmaEngine/tree/vulkan) in which we attempt to hook Vulkan API and which succeeded almost as expected (with some reservations and I plan to do a stress test with large number (millions perhaps billions of triangles)). But let me first chalk out the partial-abstractions acting like an interface between the static routines, in the above block, and low level Vulkan commands. The following are the Vulkan adaptations of Karma's abstract classes.
1. [Vulkan Shader](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanShader.h) (derived from [Shader](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/Shader.h))
2. [Vulkan Buffer](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanShader.h) (derived from [Buffer](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/Buffer.h))
3. [Vulkan Context](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanShader.h) (derived from [Graphics Context](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/GraphicsContext.h))
4. [Vulkan RendererAPI](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.h) (derived from [RendererAPI](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/RendererAPI.h))

Please note I am using the [video](https://youtu.be/_riranMmtvI) as raw material and [vulkan-tutorial](https://vulkan-tutorial.com/) for regular checks in what I understand and write henceforth.

The goal for any decent graphics API is to provide <ins>means</ins> (tangible and intangible) to map the coordinates of a triangle (read my [blog-post](https://ravimohan.net/2020/12/19/first-triangle-drawn-by-karma/) for underlining importance of triangles in Real Time rendering) to the pixels on monitor or screen. This is it! What basically creates the market for various APIs IS the need for a hardware friendly algorithm which is considerate enough not only for scaling to billion triangles but also for providing natural fit to the taste of the programmer. Taste may include various levels of legitimate control based on what the programmer may think serves the purpose.

In order to address the scaling issue, Vulkan has come up with highly manageable Graphics Pipeline. The illustration form is shown below

![image](https://user-images.githubusercontent.com/2173654/177905986-24a2e3c1-38bd-4397-a447-942c8f8118c5.png)

The kinda orange boxes are programmable and rest are fixed processes.

Let me try to prepare an explanation to convince, despite the marathon-style code needed for simple triangle rendering, Vulkan should generate large performance gains in long run (fate won't interplay with irony, heh). But before delving into the pipeline, let me setup the context (pun intended!) for the graphics pipeline to exist and do the rendering magic. The API context is created when the relevant platform (Mac/Linux/Windows) based Windows is spawned like so (see [here](https://github.com/ravimohan1991/KarmaEngine/blob/c346c54c3eaa89246b3943211de4bfc90297dc31/Karma/src/Platform/Mac/MacWindow.cpp#L85))
```C++
switch (currentAPI)
{
	case RendererAPI::API::None:
	KR_CORE_ASSERT(false, "RendererAPI::None is not supported");
	break;
	case RendererAPI::API::OpenGL:
	m_Context = new OpenGLContext(m_Window);
	break;
	case RendererAPI::API::Vulkan:
	m_Context = new VulkanContext(m_Window);
	break;
}
```
In the primitive level, [```GraphicsContext```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/GraphicsContext.h) means interfacing ```GLFW``` Window and a decent graphics API (like what to do on Window resize or when to swap buffers). For Vulkan, and hence, consequently, for graphics pipeline, we be needing more (not the greedy more though) class matter to achieve the following 
1. Create surface
2. Way to interact with the graphics hardware in well behaved manner.
3. Verbose debugging.
4. Create Swapchain (the infrastructure responsible for display of frame buffers on hardware, for instance monitor or projector).
5. Uniform buffer GPU upload routines.
6. Shader compiler [glslang](https://github.com/KhronosGroup/glslang) initialisation and hooking.
7. Texture generating environment

**1. Create Surface**
First thing to do is create an API reference to Vulkan initialisation, like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L852). We recall that Vulkan core program is completely agnostic and there be a way to interact with the platform specific entities, for instance a GLFW Window. Therefore Vulkan implements ```WSI``` (Window System Integration) extensions methodology to contact the platform specific chores via surface. These are the logs for extensions (macOS Monterey, MacBook Pro (13-inch, M1, 2020))
```
[05:11:03][info] KARMA: 13 Vulkan extensions supported
[05:11:03][info] KARMA: +-------------------------------------------------
[05:11:03][info] KARMA: | Available Vulkan instance extensions:
[05:11:03][info] KARMA: | 1. VK_KHR_device_group_creation
[05:11:03][info] KARMA: | 2. VK_KHR_external_fence_capabilities
[05:11:03][info] KARMA: | 3. VK_KHR_external_memory_capabilities
[05:11:03][info] KARMA: | 4. VK_KHR_external_semaphore_capabilities
[05:11:03][info] KARMA: | 5. VK_KHR_get_physical_device_properties2
[05:11:03][info] KARMA: | 6. VK_KHR_get_surface_capabilities2
[05:11:03][info] KARMA: | 7. VK_KHR_surface
[05:11:03][info] KARMA: | 8. VK_EXT_debug_report
[05:11:03][info] KARMA: | 9. VK_EXT_debug_utils
[05:11:03][info] KARMA: | 10. VK_EXT_metal_surface
[05:11:03][info] KARMA: | 11. VK_EXT_swapchain_colorspace
[05:11:03][info] KARMA: | 12. VK_MVK_macos_surface
[05:11:03][info] KARMA: | 13. VK_KHR_portability_enumeration
[05:11:03][info] KARMA: +-------------------------------------------------
[05:11:03][info] KARMA: +-------------------------------------------------
[05:11:03][info] KARMA: | GLFW required extensions:
[05:11:03][info] KARMA: | 1. VK_KHR_surface
[05:11:03][info] KARMA: | 2. VK_EXT_metal_surface
[05:11:03][info] KARMA: | 3. VK_EXT_debug_utils
[05:11:03][info] KARMA: +-------------------------------------------------
```


The [code](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L624) to conjure a surface IS
```C++
void VulkanContext::CreateSurface()
{
	VkResult result = glfwCreateWindowSurface(instance, m_windowHandle, nullptr, &m_surface);

	KR_CORE_ASSERT(result == VK_SUCCESS, "Failed to create window surface");
}
```
We note that the surface influences the physical device selection.

----------------------------------------
**2. Hardware Interaction**
Once that is done, we can now perform several checks and queries for the graphics hardware available and pick most relevant one like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L691). 
On macOS logs are as follows
```
[05:11:04][info] KARMA: +-------------------------------------------------
[05:11:04][info] KARMA: | Available Graphics cards:
[05:11:04][info] KARMA: | 1. Device Name: Apple M1
[05:11:04][info] KARMA: +-------------------------------------------------
```
Once selection is done, we can safely go ahead and create instance of graphics hardware like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L631)
```C++
VkResult result = vkCreateDevice(m_physicalDevice, &createInfo, nullptr, &m_device);
KR_CORE_ASSERT(result == VK_SUCCESS, "Failed to create logical device!");
```
The ```m_device``` reference is very important because every Vulkan, and hence Real-Time graphics rendering, process/infrastructure shall query this for relevant instantiation and hardware information.

**3. SwapChain formation**
I'd like to imagine ```framebuffer``` as a final dev-finished and processed software information before it is sent to the hardware for physical display of whatever we want to render. Vulkan gives the desired generic control by requiring the programmer to specify the nature of presentation of ```images``` (on hardware) from the queue (stacked in the ```framebuffer```) and calls it ```SwapChain```. The code is written like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L538)
```C++
void VulkanContext::CreateSwapChain()
{
        ...
	VkResult result = vkCreateSwapchainKHR(m_device, &createInfo, nullptr, &m_swapChain);

	KR_CORE_ASSERT(result == VK_SUCCESS, "Failed to create swapchain!");

	vkGetSwapchainImagesKHR(m_device, m_swapChain, &imageCount, nullptr);
	m_swapChainImages.resize(imageCount);
	vkGetSwapchainImagesKHR(m_device, m_swapChain, &imageCount, m_swapChainImages.data());
        ...       
}
```
We can see why the handle ```m_device``` is helpful for erecting the infrastructure. The ... represent various checks and configuration parameters programmer can specify as per taste! This be the place you want to look if you
1. are concerned with ```VSync``` relevant issues.
2. want to tinker with ```image``` (for which we declared [```m_swapChainImages```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L589-L591)) properties including resolution and other window specific consultations.

Scratch Pad:
m_Device is for buffer creation

Flow charts are generated from [here](https://app.[diagrams.net](https://app.diagrams.net/)/)
CreateDescriptorSetLayout()
CreateDescriptorSets()
