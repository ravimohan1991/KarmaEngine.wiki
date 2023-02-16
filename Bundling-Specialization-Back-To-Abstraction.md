Karma is all about dealing with abstractions and their specialized implementations. This is the joy of multi-platform happy code. The programmer needs to put on agnostic and specialized implementation hats, if working in the entirety. We start with Karma's state [5925a8e](https://github.com/ravimohan1991/KarmaEngine/tree/5925a8efe9f5738d80a543fa8268ba1b14fdf905). Dear ImGui has been completely acquired, in the sense that members have been renamed with Karma's convention. Rendering is working with Vulkan renderer and Pranjal editor is looking like so

<img width="1440" alt="Screenshot 2023-02-15 at 15 45 40" src="https://user-images.githubusercontent.com/2173654/218999401-fe78d0e1-7bff-45ca-a0ab-cb6ab2ce31aa.png">

Aim is to catch up to this state using OpenGL renderer. Again, we presume a new rational enough programmer has entered the ```Karma``` scene with no knowledge of Karma. The first job would be to understand ```KarmaGui``` which is basically the Dear ImGui library refactored to match Karma's naming scheme. Few things to remark about are
1. KarmaGui is split into front-end (UI creating code) and back-end (renderer specific code).
2. At present, ```Vulkan``` backend is completely prepared (up to date with the current state of Pranjal editor).
3. Karma already has ```Vulkan``` and ```OpenGL``` abstractions.
4. Karma uses a technique for switching between ```Vulkan``` or ```OpenGL``` type of rendering.

So here we are going to do just that, the _polymorphism type of_ or compile-time resolution by using preprocessors. A primer is already present in Karma like [so](https://github.com/ravimohan1991/KarmaEngine/blob/5925a8efe9f5738d80a543fa8268ba1b14fdf905/Karma/src/Karma/Renderer/Shader.cpp#L30-L46)
```C++
Shader* Shader::Create(const std::string& vertexSrcFile, const std::string& fragmentSrcFile, std::shared_ptr<UniformBufferObject> ubo,
		bool bIsFile, const std::string& shaderName)
{
	switch (Renderer::GetAPI())
	{
		case RendererAPI::API::None:
			KR_CORE_ASSERT(false, "RendererAPI::None is currently not supported");
			return nullptr;
		case RendererAPI::API::OpenGL:
			return new OpenGLShader(vertexSrcFile, fragmentSrcFile, ubo, bIsFile, shaderName);
		case RendererAPI::API::Vulkan:
			return new VulkanShader(vertexSrcFile, fragmentSrcFile, ubo);
	}

	KR_CORE_ASSERT(false, "Unknown RendererAPI");
	return nullptr;
}
```
Naturally what we need to do is create an abstract class representative of all the possible backends for ```KarmaGui```.