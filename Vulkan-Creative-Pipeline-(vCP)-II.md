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

Now we arrive at the point where the role of [```VulkanRendererAPI```](https://github.com/ravimohan1991/KarmaEngine/blob/e5a4ddac7dc5d0d392845c0c0991a28b92e3f2c4/Karma/src/Platform/Vulkan/VulkanRendererAPI.cpp) can be described. For that we recall the sequence of routines ```Karma``` 
