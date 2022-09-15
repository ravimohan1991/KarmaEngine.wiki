Karma's take on implementing ```Vertex/Index Buffers``` is [```VulkanBuffer```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanBuffer.h). We intend to study the processing of vertices and indices leading to the production of ```Vulkan``` suitable objects for display. Let me focus upon vertices with the input of the format
```
vertexData = { V1A1(Coordinate):{1a, 1b, 1c}, V1A2(UV):{1U, 1V}, V1A3(Color):{1r, 1g, 1b}, V1A4:{...}, ...,
               V2A1(Coordinate):{1a, 1b, 1c}, V2A2(UV):{1U, 1V}, ...,
               .
               .
               .
             }
```
Cipher:
V#A#(N) = Vertex Number Attribute Number (Optional Name)

The ```Vulkan``` specific data-structures that we shall be using are:

1. [```VkDeviceSize```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkDeviceSize.html): For storing the total size of ```vertexData```.
2. [```VkBuffer```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkBuffer.html) : Vulkan's buffer data structure.
3. [```VkDeviceMemory```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkDeviceMemory.html) : Handle for relevant hardware memory.

Buffer instantiation is two-fold process. First we create CPU-memory accessible buffer, and from there, we upload the data to GPU memory. So the process arrow goes like
```
vertexData --> 1. Staging Buffer (CPU readable) --> 2. Final Buffer (GPU readable)
```
The reason is
> The most optimal memory has the ```VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT``` flag and is usually not accessible by the CPU on dedicated graphics cards.

Let me describe a helper function [```CreateBuffer```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanBuffer.cpp#L73)
with the arguments specifying the buffer size,  usage flags, and memory properties.
```C++
void VulkanVertexBuffer::CreateBuffer(VkDeviceSize size, VkBufferUsageFlags usage, VkMemoryPropertyFlags properties,
	VkBuffer& buffer, VkDeviceMemory& bufferMemory)
{
	VkBufferCreateInfo bufferInfo{};
	bufferInfo.sType = VK_STRUCTURE_TYPE_BUFFER_CREATE_INFO;
	bufferInfo.size = size;
	bufferInfo.usage = usage;
        bufferInfo.sharingMode = VK_SHARING_MODE_EXCLUSIVE;

	VkResult result = vkCreateBuffer(m_Device, &bufferInfo, nullptr, &buffer);

	KR_CORE_ASSERT(result == VK_SUCCESS, "Failed to create vertexbuffer");

	VkMemoryRequirements memRequirements;
	vkGetBufferMemoryRequirements(m_Device, buffer, &memRequirements);

	VkMemoryAllocateInfo allocInfo{};
	allocInfo.sType = VK_STRUCTURE_TYPE_MEMORY_ALLOCATE_INFO;
	allocInfo.allocationSize = memRequirements.size;
	allocInfo.memoryTypeIndex = FindMemoryType(memRequirements.memoryTypeBits, properties);

	VkResult resultm = vkAllocateMemory(m_Device, &allocInfo, nullptr, &bufferMemory);

	KR_CORE_ASSERT(resultm == VK_SUCCESS, "Failed to allocate vertexbuffer memory");
	vkBindBufferMemory(m_Device, buffer, bufferMemory, 0);
}
```
[```sharingMode```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkSharingMode.html) is an enum specifying the accessibility of the resource to single or multiple queue families (for our purposes, buffer is meant for graphics queue only), hence the ```VK_SHARING_MODE_EXCLUSIVE```. With the size and usage ([```VK_BUFFER_USAGE_TRANSFER_SRC_BIT```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkBufferUsageFlagBits.html#_description) meaning transferrable) specification, we create the Vulkan buffer.

Next, we query for the memory requirements (for desired control, may give performance advantage) by querying the device with the buffer created in the previous step. [```VkGetBufferMemoryRequirements```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/vkGetBufferMemoryRequirements.html) is handy for the purpose.

Finally, the memory is allocated (with the [property](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkMemoryPropertyFlagBits.html#_description) of ```vkMapMemory``` enabled and enough gap be present between the ```host``` and ```device```) and buffer is bound to that. This is what we are calling staging buffer. It is visible to host only (for dedicated ICs). The code [is](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanBuffer.cpp#L16)
```C++
CreateBuffer(bufferSize, VK_BUFFER_USAGE_TRANSFER_SRC_BIT, VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT | VK_MEMORY_PROPERTY_HOST_COHERENT_BIT,
			stagingBuffer, stagingBufferMemory);
```

Next, we shall instantiate the buffer for local device's access, using the same ```CreateBuffer``` abstraction, but, with device relevant flags. For that we need a way to bring the memory object (of staging buffer) into the application address space for relevant operations (like uploading to GPU). The code begins with the following [lines](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanBuffer.cpp#L20-L22)
```
void* data;
vkMapMemory(m_Device, stagingBufferMemory, 0, size, 0, &data);
memcpy(data, vertices, (size_t)size);
vkUnmapMemory(m_Device, stagingBufferMemory);
```
[```vkMapMemory```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/vkMapMemory.html) does the trick and attaches the "host-accessible (CPU accessible here) pointer to the beginning of the application mapped range".

[```memcpy```](https://cplusplus.com/reference/cstring/memcpy/) fills up the range or application residing memory object with the data we so meticulously bundled earlier. After that we free the memory and happy ending!

Finally it is GPU upload ready buffer creation (sti) like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanBuffer.cpp#L24)
```C++
CreateBuffer(size, VK_BUFFER_USAGE_TRANSFER_DST_BIT | VK_BUFFER_USAGE_VERTEX_BUFFER_BIT, VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT,
			m_VertexBuffer, m_VertexBufferMemory);
```

-------------------------------------------------------------------------

So we have host-accessible and device-accessible buffers along with corresponding memories. We can merrily copy the ```stagingBuffer``` to ```m_VertexBuffer``` which I think means uploading data to GPU. The code [is](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanBuffer.cpp#L39)

```C++
void VulkanVertexBuffer::CopyBuffer(VkBuffer srcBuffer, VkBuffer dstBuffer, VkDeviceSize size)
{
	VkCommandBufferAllocateInfo allocInfo{};
	allocInfo.sType = VK_STRUCTURE_TYPE_COMMAND_BUFFER_ALLOCATE_INFO;
	allocInfo.level = VK_COMMAND_BUFFER_LEVEL_PRIMARY;
	allocInfo.commandPool = VulkanHolder::GetVulkanContext()->GetCommandPool();
	allocInfo.commandBufferCount = 1;

	VkCommandBuffer commandBuffer;
	vkAllocateCommandBuffers(m_Device, &allocInfo, &commandBuffer);

	VkCommandBufferBeginInfo beginInfo{};
	beginInfo.sType = VK_STRUCTURE_TYPE_COMMAND_BUFFER_BEGIN_INFO;
	beginInfo.flags = VK_COMMAND_BUFFER_USAGE_ONE_TIME_SUBMIT_BIT;

	vkBeginCommandBuffer(commandBuffer, &beginInfo);

	VkBufferCopy copyRegion{};
	copyRegion.size = size;
	vkCmdCopyBuffer(commandBuffer, srcBuffer, dstBuffer, 1, &copyRegion);

	vkEndCommandBuffer(commandBuffer);

	VkSubmitInfo submitInfo{};
	submitInfo.sType = VK_STRUCTURE_TYPE_SUBMIT_INFO;
	submitInfo.commandBufferCount = 1;
	submitInfo.pCommandBuffers = &commandBuffer;

	vkQueueSubmit(VulkanHolder::GetVulkanContext()->GetGraphicsQueue(), 1, &submitInfo, VK_NULL_HANDLE);
	vkQueueWaitIdle(VulkanHolder::GetVulkanContext()->GetGraphicsQueue());

	vkFreeCommandBuffers(m_Device, VulkanHolder::GetVulkanContext()->GetCommandPool(), 1, &commandBuffer);
}
```
In effect that should mean issuing commands to perform the copying as envisioned above along with the usual bells and whistles.

-------------------------------------------------------------------------

Now we arrive at the point where the role of [```VulkanRendererAPI```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.cpp) can be described. For that we recall the sequence of routines ```Karma``` calls during the ```OnUpdate``` operation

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
Clearly the role of ```VulkanRendererAPI``` is to accept the ```m_ClearColor``` parameter and provide a ```Vulkan``` means to Karma for issuing the draw commands for a given scene. So let me dissect it and explain how seemingly disparate things (OpenGL and Vulkan rendering) are handled by alignment within the same logical (```OnUpdate``` sequence) structure.

First, in the [```BeginScene```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.cpp#L34)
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
command buffers are allocated. For that we basically fish for the ```CommandPool``` which we instantiated while creating the [```VulkanContext```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L482) and match the ```m_CommandBuffers``` size with that of ```SwapChainFrameBuffer``` (for obvious reason of painting on them separately?).

The section between ```BeginScene``` and ```Submit``` is a gray area for me, in the sense, that I need to identify the ```Vulkan``` equivalent of ```OpenGL```'s [```glBindVertexArray```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/OpenGL/OpenGLVertexArray.cpp#L48). Is it the generation of ```Vulkan``` graphics-pipeline which includes [```m_bindingDescription```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L69) when there are multiple ```VulkanVertexArrays``` meaning multiple graphics-pipelines.

Moving on, for ```Submit```, ```OpenGL``` issues the [```glDrawElements```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/OpenGL/OpenGLRendererAPI.cpp#L16) call. ```Vulkan``` equivalent is a sequence of the following
```
1. Record the commandbuffers
2. Submit the commandbuffers
3. Reset the commandbuffers
``` 
also this is the place where a seminar on ```Syncronicity``` is relevant, so we will be discussing that.

### Recording CommandBuffers
The relevant code can be found [here](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.cpp#L58). We will be needing the following raw materials (in this specific order)
1. Renderpass (the one specifying number of depth buffers, color attachments)
2. Framebuffer (finished image and render-ready information)
3. SwapchainExtent (how much fraction of window frame to use for rendering)
4. ClearColor 
5. VulkanVertexArrays (consisting of graphics-pipeline (each?), vertexbuffers, and indexbuffers)

The recording basically involves (frame by frame?)
1. supplying the renderpass, framebuffer, swapchainextent, and clearcolor information to commandbuffers
2. iterating through all the vertexarrays and doing the necessary binding of pipelines (implying one vertexarray should have one graphics pipeline), vertex and index buffers, descriptor sets (for uniforms and textures and all that).

### Submit CommandBuffers
Submitting the commandbuffers is a Herculean task because most of the acclaimed ```Vulkan``` advantage would be realized if this step is taken properly, I think. The final code block that is the exclamation mark to everything, punctuated by (Rage) coffee sips, that has led to this point. So we understand it right with all the complexity analysis and how different disparate parts fit together in harmonious way. A high-level overview of what we want to achieve is (for each rendering loop)

1. Wait for the previous frame to finish
2. Acquire an image from the swap chain
3. Record a command buffer which draws the scene onto that image
4. Submit the recorded command buffer
5. Present the swap chain image

We would want to encapsulate all of the above steps under the umbrella of [```SubmitCommandBuffers```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.cpp#L162). A chief ```Vulkan``` advantage is the ```syncronization``` primitive
> A core design philosophy in Vulkan is that synchronization of execution on the GPU is explicit. The order of operations is up to us to define using various synchronization primitives which tell the driver the order we want things to run in. This means that many Vulkan API calls which start executing work on the GPU are asynchronous, the functions will return before the operation has finished.

There are three function calls, done simultaneously (please see [```SubmitCommandBuffers```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.cpp#L162)), which have operations needing varied time periods for completion, depending upon the complexity of tasks.

1. Acquire an image from the swap chain ([```vkAcquireNextImageKHR```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/vkAcquireNextImageKHR.html))
2. Execute commands that draw onto the acquired image ([```vkQueueSubmit```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/vkQueueSubmit.html))
3. Present that image to the screen for presentation, returning it to the swapchain ([```vkQueuePresentKHR```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/vkQueuePresentKHR.html))

Thus, as apparent, they are resource heavy (issuing drawcalls and executing is no turbo-C++ job) which justify their "```async```" nature and ```Vulkan``` provides tools to handle just that. Since the function **operations** are asynchronous, ```SubmitCommandBuffers``` returns before the completion of functions' operations and it becomes our duty (or job) to ensure that the operations are done in the specified order because each of the "next" function operation needs the "previous" function operation to complete first.

There are two kinds of ```Vulkan``` primitives that we shall be using
1. [Semaphores](https://vulkan-tutorial.com/en/Drawing_a_triangle/Drawing/Rendering_and_presentation#page_Semaphores) - Waiting happens on the GPU (device) side
2. [Fences](https://vulkan-tutorial.com/en/Drawing_a_triangle/Drawing/Rendering_and_presentation#page_Fences) - Waiting happens on the CPU (host) side

The common factor is the existence of a way to flag the completion of tasks (when aptly recorded commandbuffers are submitted via [vkQueueSubmit](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/vkQueueSubmit.html)) on the device (GPU), for host (CPU) issued instructions. Once the flag becomes ```signaled```, that marks the culmination of the task, meaning next task on the list can begin (with unsignaled flag). Thus we can have ordered execution of tasks irrespective of their operation time-periods. The primitives come in handy for "synchronizing" operations on CPU and GPU in an orderly fashion. On [Vulkan-Tutorial](https://vulkan-tutorial.com/en/Drawing_a_triangle/Drawing/Rendering_and_presentation#page_Semaphores) much harsh word, block, is used, whereas we would like to think that as graceful waiting of CPU for completion of operations on GPU (for instance downloading of image data for storing in HDD).

We basically have two things to take care of, in this routine ([```SubmitCommandBuffers```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.cpp#L162)). Namely 
1. SwapChain operations (running sequence of whatever we have recorded in CommandBuffers)
2. Waiting for the previous frame for completion

Since swapchain operations are done on GPU (device) side, we can merrily keep on following later instructions, in the CPU (host), without bothering if they got completed on the device. So, in the big picture, we have
```C++
virtual void OnUpdate(float deltaTime) override
{ 
        ...
	Karma::Renderer::Submit()
        {
		Vulkan::DrawIndexed()
                {
 			RecordCommandBuffers();
                        SubmitCommandBuffers()
                        {
                                
                        }
                }
        }      
	...
}
```
Now let me make certain assumptions, just so it is simple enough to explain what happens during each game-rendering loop
1. Vsync is on
2. Monitor has refresh rate of 60.00 Hz

This would imply that in each second, there is a need for 60 iterations of ```OnUpdate``` routine with the bottle-neck determined by the ```SubmitCommandBuffers``` (involving intense rendering draw-calls and whatnot). Here we visit the swapchain section where we declared the presentmode like [so](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanContext.cpp#L543)
```C++
void VulkanContext::CreateSwapChain()
{
	...
	VkPresentModeKHR presentMode = ChooseSwapPresentMode(swapChainSupport.presentModes);// Analogous to v-sync
	...
}
```
Specifically we are looking for the enum ```VK_PRESENT_MODE_MAILBOX_KHR``` for locking update frequency. More information is present [here](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkPresentModeKHR.html#_description).

So, at the start of the ```SubmitCommandBuffers```, we want to wait until the previous frame has finished, so that the command buffer and semaphores are available for use. To do that, we write (leverage [```vkWaitForFences```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/vkWaitForFences.html))
```C++
vkWaitForFences(VulkanHolder::GetVulkanContext()->GetLogicalDevice(), 1, &m_InFlightFences[m_CurrentFrame], VK_TRUE, UINT64_MAX);
``` 
The [vkWaitForFences](https://www.khronos.org/registry/vulkan/specs/1.0/man/html/vkWaitForFences.html) function takes an array of fences and waits on the host for either any or all of the fences to be signaled before returning. The VK_TRUE we pass here indicates that we want to wait for all fences, but in the case of a single one it doesn't matter. This function also has a timeout parameter that we set to the maximum value of a 64 bit unsigned integer, UINT64_MAX, which effectively disables the timeout.

The philosophy behind concept of "Frames in Flight" is "why should the command recording of **other** frames on **host** (CPU), suffer or interfere, due to the waiting (via ```vkWaitForFences```) of, or, more harshly, blockage of the instructions on the same **host**, for complete rendering of a frame on **device** (GPU)". Thus the recording of command buffers for subsequent frame may happen whilst the current frame buffer is being rendered on the monitor, whose processing is done on GPU (device). (May need to consider the no-GPU scenario?)

The resources that we have in the current scenario are
1. Commandbuffers[imageindex]
2. Semaphores[framenumber] (ImageAvailable and Renderfinished)
3. Fences[framenumber]
4. UniformBuffers[imageindex]
5. UniformBuffers Memory[imageindex]

A well behaved algorithm suitable for our purposes is chalked out below:

![image](https://user-images.githubusercontent.com/2173654/184116761-b5b9d046-4ae4-4707-8065-ef55bf5913bd.png)

Here we are managing multiple "frames-on-fly" in order to respect the philosophy written above. The algorithm shall be refined as I mould it into daily use.

Let me imagine the following scenario:
We have two parameters, ```MAX_FRAMES_IN_FLIGHT``` and the ```m_swapChainImages``` size. The algorithm basically takes an "empty" (or flagged clear, defined later) frame, acquires an image (from swapchain), encapsulates within the frame (using command buffers, descriptors, and whatnot) and finally sends the frame to the GPU whilst waiting for the subsequent (pre-sequent?) frames to clear (i.e culmination of image rendering by GPU and successful retiring back to swap chain stack) and reiterating the process if empty frame is found this way.

It seems ```MAX_FRAMES_IN_FLIGHT``` shouldn't exceed swapchainimage array size.