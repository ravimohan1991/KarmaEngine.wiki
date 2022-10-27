Here I will mention the non-conventional ```casts``` used in Karma.

## ```static_pointer_cast```
This is a cast for smart pointers. For example see [here](https://github.com/ravimohan1991/KarmaEngine/blob/78abd86a5326fd6bae592c3510bfb8ede3a0abc1/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L315)
```C++
void VulkanVertexArray::SetIndexBuffer(const std::shared_ptr<IndexBuffer>& indexBuffer)
{
	indexBuffer->Bind();

	m_IndexBuffer = std::static_pointer_cast<VulkanIndexBuffer>(indexBuffer);

	GenerateVulkanVA();
}
```
Note the Unreal Engine style of casting which doesn't use ```*``` for casting.
## ```reinterpret_cast```
This cast is used to convert a pointer of certain data-type into the pointer of any other data-type. An example can be found [here](https://github.com/ravimohan1991/KarmaEngine/blob/78abd86a5326fd6bae592c3510bfb8ede3a0abc1/Karma/src/Platform/Vulkan/VulkanVertexArray.cpp#L255)
```C++
VkShaderModule VulkanVertexArray::CreateShaderModule(const std::vector<char>& code)
{
	VkShaderModuleCreateInfo createInfo{};
	createInfo.sType = VK_STRUCTURE_TYPE_SHADER_MODULE_CREATE_INFO;
	createInfo.codeSize = code.size();
	createInfo.pCode = reinterpret_cast<const uint32_t*>(code.data());

	VkShaderModule shaderModule;
	VkResult result = vkCreateShaderModule(m_device, &createInfo, nullptr, &shaderModule);

	KR_CORE_ASSERT(result == VK_SUCCESS, "Failed to create shader module!");

	return shaderModule;
}
```
The ```createInfo.pCode``` pointer is of the type ```uint32_t```. For more information see [here](https://raw.githubusercontent.com/Overv/VulkanTutorial/master/ebook/Vulkan%20Tutorial%20en.pdf) page 106.

-------------------------------------------------------------------------------------------------
A crash course on difference between ```static_cast``` and ```dynamic_cast```. ```dynamic_cast``` is a runtime cast which is used for _only_ for polymorphic types. For example consider
```C++
class Base
{
public:
	virtual void test()
	{
	}
};

class Child : public Base
{
public:
	virtual void test() override
	{
	}
};

int main()
{
	Base* base = new Child();
	Child* ch = dynamic_cast<Child*>(base);

	if (ch)
	{
		std::cout << "Success for dynamic_cast";
	}

	delete base;
}
```
Here ```Child``` and ```Base``` are polymorphic types. Now consider the example for ```static_cast```
```C++
class Base
{
};

class Child : public Base
{
};

int main()
{
	Base* base = new Child();
	Child* ch = static_cast<Child*>(base);

	if (ch)
	{
		std::cout << "Success for static_cast";
	}

	delete base;
}
```
Note that ```static_cast``` can be used for polymorphic types too. For more information read the answers [here](https://stackoverflow.com/questions/332030/when-should-static-cast-dynamic-cast-const-cast-and-reinterpret-cast-be-used).

--------------------------------------------------------------------------------------------------------
A [crash-course](https://www.geeksforgeeks.org/difference-between-const-int-const-int-const-and-int-const) on C/C++ pointer gymnastics.