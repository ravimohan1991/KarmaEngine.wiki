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
│   │       │
│   │       └───Linux
│   │       └───Mac
│   │       └───OpenGL
│   │       └───VUlkan
│   │       └───Windows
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

The layer takes care of what platform we are running on (indirectly via APIs) and which rendering API we are rocking with. Then the concept of cross matching (within the scope of API-Platform support alliances) is obvious. Please note that the platform links are indirect at the moment, the Vulkan and OpenGL drivers deal with the Operating Systems. Let me outline of the Rendering Engine (RE) functioning. In a typical Rendering loop, the following lines of code are a must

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

* [Render Command](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/RenderCommand.h): Is a static class with the rendering structure (curtsey [TheCherno](https://www.youtube.com/user/TheChernoProject)) and with the runtime-polymorphism responsibility to direct the calls to appropriate API (specified [here](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/RendererAPI.cpp#L5)). It holds the reference to ```RendererAPI``` which could be Vulkan or OpenGL after doing their initialisation specified in [```RendererAPI.cpp```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/RendererAPI.cpp#L5).

* [Renderer](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/Renderer.h): A data-oriented static class containing the ```scene``` information (for instance camera) for relevant processing, and, rendering API information for Karma.

There is an entire [branch](https://github.com/ravimohan1991/KarmaEngine/tree/vulkan) in which we attempt to hook Vulkan API and which succeeded almost as expected (with some reservations and I plan to do a stress test with large number (millions perhaps billions of triangles)). But let me first chalk out the partial-abstractions acting like an interface between the static routines, in the above block, and low level Vulkan commands. The following are the Vulkan adaptations of Karma's abstract classes.
1. [Vulkan Shader](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanShader.h) (derived from [Shader](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/Shader.h))
2. [Vulkan Buffer](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanShader.h) (derived from [Buffer](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/Buffer.h))
3. [Vulkan Context](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanShader.h) (derived from [Graphics Context](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/GraphicsContext.h))
4. [Vulkan RendererAPI](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.h) (derived from [RendererAPI](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/RendererAPI.h))
5. [Vulkan VertexArray](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.h) (derived from [VertexArray](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/VertexArray.h))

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
Note that the pointer ```m_Context``` is raw and we explicitly control the lifetime of the relevant object. A choice of personal taste!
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

On the other hand, ```m_physicalDevice``` is more direct reference to the GPU, used chiefly for querying the "primitive" properties like available extensions, queue families, and device features.

**3. SwapChain formation**
I'd like to imagine ```FrameBuffer``` as a final dev-finished and processed software information before it is sent to the hardware for physical display of whatever we want to render. Vulkan gives the desired generic control by requiring the programmer to specify the nature of presentation of ```images``` (on hardware) from the queue (stacked in the ```FrameBuffer```) and calls it ```SwapChain```. The code is written like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L538)
```C++
void VulkanContext::CreateSwapChain()
{
        VkPresentModeKHR presentMode = ChooseSwapPresentMode(swapChainSupport.presentModes);// Analogous to v-sync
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
3. want to manipulate post-processing and similar other effects

Furthermore, we require a good interpreter for looking to the ```image```. Vulkan calls it ```VkImageView``` and we implement that like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L597)
```C++
void VulkanContext::CreateImageViews()
{
	m_swapChainImageViews.resize(m_swapChainImages.size());

	for (size_t i = 0; i < m_swapChainImages.size(); i++)
	{
		VkImageViewCreateInfo createInfo{};
		...

		VkResult result = vkCreateImageView(m_device, &createInfo, nullptr, &m_swapChainImageViews[i]);

		KR_CORE_ASSERT(result == VK_SUCCESS, "Failed to create image views!");
	}
}
```
We note that the number of ```VkImageView``` objects should match number of SwapChain images.

Next, we create a [```RenderPass```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L1103) which sets the collective property of ```images``` that we want on screen (```FrameBuffer``` attachments), for instance number of z-buffers ([depth buffers](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L1119-L1127)), [color buffers](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L1105-L1113), and how to handle them during rendering operations (how to deal with the attachment data, ```loadOp``` and ```storeOp```, and also setting some flags in their [dependancies](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L1139-L1144)). 

Moving on, we now prepare a setup for ```CommandBuffers```. The great Vulkan advantage is to issue all the related commands (functions calls), for instance   , in a single go thus unleashing Vulkan's inner beast to perform all the optimisations and hardware based processing in apt batches and yielding the desired output on screen. Note that in ```VulkanContext``` we don't actually create the command buffers but rather set a context for their generations like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L482-L494)
```C++
void VulkanContext::CreateCommandPool()
{
	QueueFamilyIndices queueFamilyIndices = FindQueueFamilies(m_physicalDevice);

	VkCommandPoolCreateInfo poolInfo{};
	poolInfo.sType = VK_STRUCTURE_TYPE_COMMAND_POOL_CREATE_INFO;
	poolInfo.queueFamilyIndex = queueFamilyIndices.graphicsFamily.value();
	poolInfo.flags = VK_COMMAND_POOL_CREATE_RESET_COMMAND_BUFFER_BIT;

	VkResult result = vkCreateCommandPool(m_device, &poolInfo, nullptr, &m_commandPool);

	KR_CORE_ASSERT(result == VK_SUCCESS, "Failed to create command pool!");
}
```
This is basically the memory [management](https://vulkan-tutorial.com/Drawing_a_triangle/Drawing/Command_buffers) control for command buffers designation as per programmer's taste.

Now we arrive at an adventurous stage of establishing new "depth" dimension such that the beholder (yeah gotcha class IX English literature!!) experiences the "gravity of depth". Sure enough, z-buffers measure and introduce the concept of relative perspective of objects in the game world, but that is strictly for graphics computation (LODs for instance, I am guessing), but the result is Escher type projection like so

![196601920_3986661138037355_534666816977014794_n](https://user-images.githubusercontent.com/2173654/178130901-ce387ae1-f651-4a10-b20a-15418e2be600.jpg)

Vulkan is aware of the relative separation between two sheets (along z-axis) but has no clue which triangles to cull and how to do that. Enter [```DepthImaging```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L143), for issuing proper instructions on triangles culling.
```C++
void VulkanContext::CreateDepthResources()
{
	VkFormat depthFormat = FindDepthFormat();

        ...

	VkResult result = vkCreateImage(m_device, &imageInfo, nullptr, &m_DepthImage);
	KR_CORE_ASSERT(result == VK_SUCCESS, "Failed to create depthimage!");

	...
	vkGetImageMemoryRequirements(m_device, m_DepthImage, &memRequirements);

	...
	VkResult result1 = vkAllocateMemory(m_device, &allocInfo, nullptr, &m_DepthImageMemory);
	KR_CORE_ASSERT(result1 == VK_SUCCESS, "Failed to allocate depth image memeory");

	vkBindImageMemory(m_device, m_DepthImage, m_DepthImageMemory, 0);

	...

	result = vkCreateImageView(m_device, &viewInfo, nullptr, &m_DepthImageView);
	KR_CORE_ASSERT(result == VK_SUCCESS, "Failed to create depth imageview");
}
```

Now we actually create the ```FrameBuffers``` like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L515) (they are dependent on ```SwapChain```, ```RenderPass```, and ```DepthResources```)
```C++
void VulkanContext::CreateFrameBuffers()
{
	m_swapChainFrameBuffers.resize(m_swapChainImages.size());

	for (size_t i = 0; i < m_swapChainImages.size(); i++)
	{
		std::array<VkImageView, 2> attachments = { m_swapChainImageViews[i], m_DepthImageView };

		...

		VkResult result = vkCreateFramebuffer(m_device, &framebufferInfo, nullptr, &m_swapChainFrameBuffers[i]);

		KR_CORE_ASSERT(result == VK_SUCCESS, "Failed to create frame buffer");
	}
}
```

The concept of [```VulkanHolder```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanHolder.h) is subject to change in future (based on my understanding of pipeline), but right now it is a static container holding reference to the instance of ```VulkanContext```. I think number of ```VulkanContext``` to be equal to number of GLFW Windows because the _unique_ call to [```glfwCreateWindowsSurface```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L626) (which, for instance, makes call to [library's glw surface creation](https://github.com/ravimohan1991/glfw/blob/c511450a36099fafb94cf9f7de6c0210c92c6d63/src/cocoa_window.m#L1803) linked to libvulkan.1.dylib [```vkCreateMetalSurfaceEXT```](https://www.khronos.org/registry/vulkan/specs/1.3-extensions/man/html/vkCreateMetalSurfaceEXT.html)) per Window basis. Now it may so happen that surface might be required for non-window purposes, which I cannot think clearly, but could be remote display perhaps, then numbers shall differ.

Finally, we initialise ```glslang``` for compiling ```HLSL``` shader required for both Vulkan and OpenGL like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L119)
```C++
void VulkanContext::Init()
{
        // For glslang
	Initializeglslang();
}
```
Please note we are leaving the topic of [```synchronicity```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L116) for now, but revisit it properly when discussing ```RendererAPI```.

Now we arrive at the minor but still relevant stuff of "pushing/uploading data to GPU" which, for now, chiefly include ```UniformBufferObjects``` and ```Textures```. I shall write descriptions on them later.

----------------------------------------

So let me resume my original train of thoughts on how Vulkan is introduced in Karma. On GLFW Window creation ```VulkanContext``` is initialised, that much is clear. We have basic setup and environment for making Vulkan API calls whose visual results can be directed to the same GLFW Window. To make the actual API calls, we have [```VulkanRendererAPI```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.h)
which gets instantiated [here](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/RenderCommand.cpp#L20) (during the initialisation of ```RenderCommand```). Naturally, it seems that only one instantiation is enough, which gets confirmed by the fact that there is only one ```s_RendererAPI``` getting filled once, based on selected ```RendererAPI::API```.

The purpose of ```VulkanRndererAPI``` is to provide all the relevant (Vulkan) implementation of routines required for the ```OnUpdate``` loop chalked above. Let me show, rather first link, the implementation [here](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.cpp).

First we provide implementation for setting screen's ```ClearColor``` like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.cpp#L25)
```C++
void VulkanRendererAPI::SetClearColor(const glm::vec4& color)
{
	m_ClearColor = color;
}
```
which is utilised [here](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.cpp#L79) in the method ```VulkanRendererAPI::RecordCommandBuffers()```.

Next in the sequence is ```VulkanRendererAPI::BeginScene()``` (we note that ```VulkanRendererAPI::Clear()``` is left empty because of the ```CommandBuffer``` way of Vulkan's rendering methodology). Then the code is written like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.cpp#L34)

```C++
void VulkanRendererAPI::BeginScene()
{
	if (m_bAllocateCommandBuffers)
	{
		AllocateCommandBuffers();
		m_bAllocateCommandBuffers = false;
	}
}
```

There are several things at play and I plan to describe each one individually and the concept of emergence which confirms the notion of achieving desired complexity from simple enough set of components. As noted above, Vulkan has this philosophy of submitting or issuing draw calls or render commands in batches (for which we did ```CommandPool``` setup earlier). Hence, in the beginning of scene rendering, we check if we have command buffers allocated already. If not, then we allocate'em like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.cpp#L43)
```C++
void VulkanRendererAPI::AllocateCommandBuffers()
{
	m_commandBuffers.resize(VulkanHolder::GetVulkanContext()->GetSwapChainFrameBuffer().size());

	VkCommandBufferAllocateInfo allocInfo{};
	allocInfo.sType = VK_STRUCTURE_TYPE_COMMAND_BUFFER_ALLOCATE_INFO;
	allocInfo.commandPool = VulkanHolder::GetVulkanContext()->GetCommandPool();
	allocInfo.level = VK_COMMAND_BUFFER_LEVEL_PRIMARY;
	allocInfo.commandBufferCount = (uint32_t)m_commandBuffers.size();

	VkResult result = vkAllocateCommandBuffers(VulkanHolder::GetVulkanContext()->GetLogicalDevice(), &allocInfo, m_commandBuffers.data());

	KR_CORE_ASSERT(result == VK_SUCCESS, "Failed to create command buffers!");
}
```  
I need to understand the meaning of ```VK_COMMAND_BUFFER_LEVEL_PRIMARY```, but from surface (look what I did here!) it seems that the commands can't be used anywhere else or other command buffers.

Next, we need good way to process the [```VulkanVertexArray```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.h) constituents which chiefly include ```Materials``` and ```Meshes```. This is the point where we are ready to understand (in terms of Vulkan) the ```graphics pipeline``` we discussed earlier. 

The ```graphics pipeline``` has four programmable components out of which we will be focusing only on ```VertexShader``` and ```FragmentShader```. The pipeline is created when ```Materials``` and/or ```Meshes``` are instantiated like [so](https://github.com/ravimohan1991/KarmaEngine/blob/9edc2af2755a2b7057afa78c8835d8321b78c1a5/Application/src/KarmaApp.cpp#L36) (the link may need updation in future). The creation code [is](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L46)
```C++
void VulkanVertexArray::CreateGraphicsPipeline()
{
	VkShaderModule vertShaderModule = CreateShaderModule(m_Shader->GetVertSpirV());
	VkShaderModule fragShaderModule = CreateShaderModule(m_Shader->GetFragSpirV());

	VkPipelineShaderStageCreateInfo vertShaderStageInfo{};
	vertShaderStageInfo.sType = VK_STRUCTURE_TYPE_PIPELINE_SHADER_STAGE_CREATE_INFO;
	vertShaderStageInfo.stage = VK_SHADER_STAGE_VERTEX_BIT;
	vertShaderStageInfo.module = vertShaderModule;
	vertShaderStageInfo.pName = "main";

	VkPipelineShaderStageCreateInfo fragShaderStageInfo{};
	fragShaderStageInfo.sType = VK_STRUCTURE_TYPE_PIPELINE_SHADER_STAGE_CREATE_INFO;
	fragShaderStageInfo.stage = VK_SHADER_STAGE_FRAGMENT_BIT;
	fragShaderStageInfo.module = fragShaderModule;
	fragShaderStageInfo.pName = "main";

	VkPipelineShaderStageCreateInfo shaderStages[] = { vertShaderStageInfo, fragShaderStageInfo };

	VkPipelineVertexInputStateCreateInfo vertexInputInfo{};
	vertexInputInfo.sType = VK_STRUCTURE_TYPE_PIPELINE_VERTEX_INPUT_STATE_CREATE_INFO;
	vertexInputInfo.vertexBindingDescriptionCount = 1;
	vertexInputInfo.vertexAttributeDescriptionCount = static_cast<uint32_t>(m_attributeDescriptions.size());
	vertexInputInfo.pVertexBindingDescriptions = &m_bindingDescription;
	vertexInputInfo.pVertexAttributeDescriptions = m_attributeDescriptions.data();

	VkPipelineInputAssemblyStateCreateInfo inputAssembly{};
	inputAssembly.sType = VK_STRUCTURE_TYPE_PIPELINE_INPUT_ASSEMBLY_STATE_CREATE_INFO;
	inputAssembly.topology = VK_PRIMITIVE_TOPOLOGY_TRIANGLE_LIST;
	inputAssembly.primitiveRestartEnable = VK_FALSE;

	VkViewport viewport{};
	viewport.x = 0.0f;
	viewport.y = 0.0f;
	viewport.width = (float)VulkanHolder::GetVulkanContext()->GetSwapChainExtent().width;
	viewport.height = (float)VulkanHolder::GetVulkanContext()->GetSwapChainExtent().height;
	viewport.minDepth = 0.0f;
	viewport.maxDepth = 1.0f;

	VkRect2D scissor{};
	scissor.offset = { 0, 0 };
	scissor.extent = VulkanHolder::GetVulkanContext()->GetSwapChainExtent();

	VkPipelineViewportStateCreateInfo viewportState{};
	viewportState.sType = VK_STRUCTURE_TYPE_PIPELINE_VIEWPORT_STATE_CREATE_INFO;
	viewportState.viewportCount = 1;
	viewportState.pViewports = &viewport;
	viewportState.scissorCount = 1;
	viewportState.pScissors = &scissor;

	VkPipelineRasterizationStateCreateInfo rasterizer{};
	rasterizer.sType = VK_STRUCTURE_TYPE_PIPELINE_RASTERIZATION_STATE_CREATE_INFO;
	rasterizer.depthClampEnable = VK_FALSE;
	rasterizer.rasterizerDiscardEnable = VK_FALSE;
	rasterizer.polygonMode = VK_POLYGON_MODE_FILL;
	rasterizer.lineWidth = 1.0f;
	rasterizer.cullMode = VK_CULL_MODE_NONE;//VK_CULL_MODE_BACK_BIT;
	rasterizer.frontFace = VK_FRONT_FACE_COUNTER_CLOCKWISE;
	rasterizer.depthBiasEnable = VK_FALSE;

	VkPipelineMultisampleStateCreateInfo multisampling{};
	multisampling.sType = VK_STRUCTURE_TYPE_PIPELINE_MULTISAMPLE_STATE_CREATE_INFO;
	multisampling.sampleShadingEnable = VK_FALSE;
	multisampling.rasterizationSamples = VK_SAMPLE_COUNT_1_BIT;

	VkPipelineDepthStencilStateCreateInfo depthStencil{};
	depthStencil.sType = VK_STRUCTURE_TYPE_PIPELINE_DEPTH_STENCIL_STATE_CREATE_INFO;
	depthStencil.depthTestEnable = VK_TRUE;
	depthStencil.depthWriteEnable = VK_TRUE;
	depthStencil.depthCompareOp = VK_COMPARE_OP_LESS;
	depthStencil.depthBoundsTestEnable = VK_FALSE;
	depthStencil.stencilTestEnable = VK_FALSE;

	VkPipelineColorBlendAttachmentState colorBlendAttachment{};
	colorBlendAttachment.colorWriteMask = VK_COLOR_COMPONENT_R_BIT | VK_COLOR_COMPONENT_G_BIT
		| VK_COLOR_COMPONENT_B_BIT | VK_COLOR_COMPONENT_A_BIT;
	colorBlendAttachment.blendEnable = VK_FALSE;

	VkPipelineColorBlendStateCreateInfo colorBlending{};
	colorBlending.sType = VK_STRUCTURE_TYPE_PIPELINE_COLOR_BLEND_STATE_CREATE_INFO;
	colorBlending.logicOpEnable = VK_FALSE;
	colorBlending.logicOp = VK_LOGIC_OP_COPY;
	colorBlending.attachmentCount = 1;
	colorBlending.pAttachments = &colorBlendAttachment;
	colorBlending.blendConstants[0] = 0.0f;
	colorBlending.blendConstants[1] = 0.0f;
	colorBlending.blendConstants[2] = 0.0f;
	colorBlending.blendConstants[3] = 0.0f;

	VkGraphicsPipelineCreateInfo pipelineInfo{};
	pipelineInfo.sType = VK_STRUCTURE_TYPE_GRAPHICS_PIPELINE_CREATE_INFO;
	pipelineInfo.stageCount = 2;
	pipelineInfo.pStages = shaderStages;
	pipelineInfo.pVertexInputState = &vertexInputInfo;
	pipelineInfo.pInputAssemblyState = &inputAssembly;
	pipelineInfo.pViewportState = &viewportState;
	pipelineInfo.pRasterizationState = &rasterizer;
	pipelineInfo.pMultisampleState = &multisampling;
	pipelineInfo.pColorBlendState = &colorBlending;
	pipelineInfo.layout = m_pipelineLayout;
	pipelineInfo.renderPass = VulkanHolder::GetVulkanContext()->GetRenderPass();
	pipelineInfo.subpass = 0;
	pipelineInfo.basePipelineHandle = VK_NULL_HANDLE;
	pipelineInfo.pDepthStencilState = &depthStencil;

	VkResult resultGP = vkCreateGraphicsPipelines(m_device, VK_NULL_HANDLE,
		1, &pipelineInfo, nullptr, &m_graphicsPipeline);

	KR_CORE_ASSERT(resultGP == VK_SUCCESS, "Failed to create graphics pipeline!");

	vkDestroyShaderModule(m_device, fragShaderModule, nullptr);
	vkDestroyShaderModule(m_device, vertShaderModule, nullptr);
}
```
The summary of graphics-pipeline creation is as follows
1. First convert all the vertex/fragment shaders into the form ([VkShaderModule](https://www.khronos.org/registry/vulkan/specs/1.3-extensions/man/html/VkShaderModule.html)) Vulkan understands.
2. Configure settings for them and create relevant handle Vulkan can understand.
3. Specify the vertex data (vertexInputInfo{}), parsed from ```Mesh```'s vertexbuffer (my personal favorite [algorithm](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L212)!), stored in [```m_bindingDescription```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L219-L221) and [```m_attributeDescriptions```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L212) (which are different from [```DescriptorSet dstBinding```](https://www.khronos.org/registry/vulkan/specs/1.3-extensions/man/html/VkWriteDescriptorSet.html) like done [here](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L339-L347) and [here](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L280), which, in turn, match with the [```VertexShader```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Resources/Shaders/shader.vert#L6-L8) locations).
4. Then we arrive at the point where we define the primitives type for rendering, via ```InputAssembly```. Needless to say, the topology we think naturally fits our taste is ```VK_PRIMITIVE_TOPOLOGY_TRIANGLE_LIST``` (read the [blog-post](https://ravimohan.net/2020/12/19/first-triangle-drawn-by-karma/) if not convinced with triangular granulation!).
5. ```ViewPort``` is the specification where in the ```FrameBuffer``` and with what extent the drawing of triangles (the output) is to be done. We recall that ```FrameBuffer``` extent is predicated upon ```SwapChainExtent``` (see [here](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L528-L529)). 

    > ```SwapChainExtent``` is the YardStick of hardware's imaging size capabilities!
    -The_Cowboy 
                                                                                                                                                       
    ```Scissors``` is basically triangle-culler which ensures triangles remain within the specified frame like so
    ![image](https://user-images.githubusercontent.com/2173654/178700065-57dfda96-3a9e-4683-89cc-5af3266819ec.png)

6. Moving on, we specify the rasterizer's properties which are remarkable to me personally. So let me devote some attention (for verbose information please consult [here](https://vulkan-tutorial.com/Drawing_a_triangle/Graphics_pipeline_basics/Fixed_functions))
    - If ```depthClampEnable``` is set to ```VK_TRUE```, then fragments that are beyond the near and far planes are clamped to them as opposed   to discarding them. This is useful in some special cases like shadow maps.
    
    - The ```polygonMode``` determines how fragments are generated for geometry. The following modes are available:

        - ```VK_POLYGON_MODE_POINT```: polygon vertices are drawn as points

        - ```VK_POLYGON_MODE_FILL```: fill the area of the polygon with fragments

        - ```VK_POLYGON_MODE_LINE```: polygon edges are drawn as lines
  
      ![VulkanPrimitesFillMode](https://user-images.githubusercontent.com/2173654/178858937-0117058b-292b-4909-b101-ef6e51d715d5.png)

    - The ```cullMode``` variable determines the type of face culling to use. You can disable culling, cull the front faces, cull the back faces or both. The frontFace variable specifies the vertex order for faces to be considered front-facing and can be clockwise or counterclockwise.

7. Multisampling is the next one on list. It is chiefly used for anti-aliasing.
8. Depth stencil test is for just what the name suggests, testing the depth of new fragments against the depth buffer present already and discard on the spedified basis. The ```depthCompareOp``` field specifies the comparison that is performed to keep or discard fragments. We're sticking to the convention of lower depth = closer, so the depth of new fragments should be less. And this is how we get rid of Escher nuiance (if we want that is).
9. After a fragment shader has returned a color, it needs to be combined with the color that is already in the framebuffer. This transformation is known as color blending and there are two ways to do it:

    - Mix the old and new value to produce a final color
    - Combine the old and new value using a bitwise operation

    If blendEnable is set to ```VK_FALSE```, then the new color from the fragment shader is passed through unmodified. Otherwise, the two mixing  operations are performed to compute a new color. The resulting color is AND'd with the colorWriteMask to determine which channels are actually passed through.

----------------------------------------

Now that we understand the graphics pipeline let me focus my attention towards the notion of ```DescriptorSets```. The push constants can be used to upload the data (like coordinates etc) from CPU to GPU, but in a limited size. For larger size of data, other than vertex/index buffers, for instance texutres/uniforms, Vulkan provides the notion of ```DescriptorSets``` using which we can upload entire the data (encapsulated by the datasturcture```VkBuffer```) to GPU. The relevant wrapper for the process is ```VkDescriptorSet```.

Every ```DescriptorSet``` instantiation consists of three parts:
1. Creation of a ```pool```, a memory management scheme, from which the ```VkDescriptorSets``` are allocated.
2. Creation of layout specifying the apt bindings.
3. Creation of the actual descriptor sets by culminating with the writing in the GPU.

Now we delve deep into the process in some details.

1. [```CreateDescriptorPool```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L252): Here our chief focus is to first list the [type](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkDescriptorType.html) of buffers, via [```VkDescriptorPoolSize```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkDescriptorPoolSize.html), that we will be using with our ```VertexArray``` and adjust them (```descriptorCount``` number) as per the ```SwapChain``` image numbers. Then we create the ```pool``` based on the data thus generated and breathe freely as far as memory management is concerned!

2. [```CreateDescriptorSetLayout```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L270): Here we specify the [```binding```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkDescriptorSetLayoutBinding.html) and flags for each descriptor-type. This is the binding that we specify in the shader like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Resources/Shaders/shader.vert#L14)
    ```GLSL
    layout(std140, binding = 0) uniform MVPUniformBufferObject
    {
        mat4 u_Projection;
        mat4 u_View;
    };
    ```

3. [```CreateDescriptorSets```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L309): Now we actually prepare working instances of the ```VkDescriptorSet``` by first resizing, in conformation with the ```SwapChain``` image size, then allocating them via [```vkAllocateDescriptorSets```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/vkAllocateDescriptorSets.html). Finally we write buffer/image information using [```VkWriteDescriptorSet```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkWriteDescriptorSet.html) like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L326-L353), image by image of the ```SwapChain```
    ```C++
    descriptorWrites[0].sType = VK_STRUCTURE_TYPE_WRITE_DESCRIPTOR_SET;
    descriptorWrites[0].dstSet = m_descriptorSets[i];
    descriptorWrites[0].dstBinding = m_Shader->GetUniformBufferObject()->GetBindingPointIndex();
    descriptorWrites[0].dstArrayElement = 0;
    descriptorWrites[0].descriptorType = VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER;
    descriptorWrites[0].descriptorCount = 1;
    descriptorWrites[0].pBufferInfo = &bufferInfo;
    ```
    As far as I can see, it seems ```dstBinding``` should match the ```VkDescriptorSetLayout```'s ```binding``` (an [insight](https://gamedev.stackexchange.com/a/189951)).

----------------------------------------

In this section, we would like to understand the notion of binding of ```VertexBuffer``` and ```IndexBuffer``` via ```GrpahicsPipelie```. First we observe that the ```VertexShader``` should have the following [code](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Resources/Shaders/shader.vert#L6-L8) (or, to say the least, in effect)
```GLSL
layout(location = 0) in vec3 inPosition;
layout(location = 1) in vec2 inUV;
layout(location = 2) in vec4 inColor;
```
They (layout(loation = 0) etc) are known as [```Attribute Indices```](https://www.khronos.org/opengl/wiki/Layout_Qualifier_(GLSL)#Vertex_shader_attribute_index) useful for identifying the sequece of attributes in a well behaved (interleaved) ```VertexBuffer```. Karma has a decent algorithm ([code](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/Mesh.cpp#L119)) for interleaving and forming [```BufferLayout```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/Buffer.h#L110) (for strategic bulk binding to ```CommandBuffers```, especially for Vulkan) like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/Mesh.cpp#L174-L194)
```C++
void Mesh::GaugeVertexDataLayout(aiMesh* meshToProcess, BufferLayout& buffLayout)
{
	buffLayout.PushElement({ ShaderDataType::Float3, "v_Position" }); <------------- Corresponds to layout(location = 0)

	if (meshToProcess->mTextureCoords != nullptr)
	{
		buffLayout.PushElement({ ShaderDataType::Float2, "v_UV" }); <------------- Corresponds to layout(location = 1)
	}
	if (meshToProcess->mColors[0] != nullptr)
	{
		buffLayout.PushElement({ ShaderDataType::Float4, "v_Color" }); <------------- Corresponds to layout(location = 2)
	}
	if (meshToProcess->mNormals != nullptr)
	{
		buffLayout.PushElement({ ShaderDataType::Float3, "v_Normal" }); <------------- Corresponds to so on ...
	}
	if (meshToProcess->mTangents != nullptr)
	{
		buffLayout.PushElement({ ShaderDataType::Float3, "v_Tangent" });
	}
}
```
Now let me chalk out the pseudo code for the interleaving of ```VertexBuffer``` and caching the information in apt data-structures.
![image](https://user-images.githubusercontent.com/2173654/180890681-03c2ce3c-fc0c-437b-99ed-fc1673544bf3.png)

Once ```VertexData``` and ```IndexData``` data blocks are prepared, the relevant implementation of ```Vertex/IndexBuffer``` (based on [```RendererAPI::s_API```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Karma/Renderer/RendererAPI.cpp#L5)) takes over and instantitiates corresponding, tailored processed, buffer.

----------------------------------------

Let me devote some energy                                  


Flow charts are generated from [here](https://app.[diagrams.net](https://app.diagrams.net/)/)

CreateDescriptorSetLayout()
CreateDescriptorSets()
