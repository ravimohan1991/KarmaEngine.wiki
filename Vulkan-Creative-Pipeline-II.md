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
2. [```VkBuffer```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkBuffer.html) :
3. [```VkDeviceMemory```](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VkDeviceMemory.html) :
