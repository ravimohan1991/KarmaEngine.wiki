Karma is all about dealing with abstractions and their specialized implementations. This is the joy of multi-platform happy code. The programmer needs to put on agnostic and specialized implementation hats, if working in the entirety. We start with Karma's state [5925a8e](https://github.com/ravimohan1991/KarmaEngine/tree/5925a8efe9f5738d80a543fa8268ba1b14fdf905). Dear ImGui has been completely acquired, in the sense that members have been renamed with Karma's convention. Rendering is working with Vulkan renderer and Pranjal editor is looking like so

<img width="1440" alt="Screenshot 2023-02-15 at 15 45 40" src="https://user-images.githubusercontent.com/2173654/218999401-fe78d0e1-7bff-45ca-a0ab-cb6ab2ce31aa.png">

Aim is to catch up to this state using OpenGL renderer. Again, we presume a new rational enough programmer has entered the ```Karma``` scene with no knowledge of Karma. The first job would be to understand ```KarmaGui``` which is basically the Dear ImGui library refactored to match Karma's naming scheme. Few things to remark about are
1. KarmaGui is split into front-end (UI creating code) and back-end (renderer specific code).
2. At present, ```Vulkan``` backend is completely prepared (up to date with the current state of Pranjal editor).
3. Karma already has ```Vulkan``` and ```OpenGL``` abstractions.
4. Karma uses a technique for switching between ```Vulkan``` or ```OpenGL``` type of rendering.

So here we are going to do just that, the runtime _polymorphism_ or run-time resolution. A primer is already present in Karma like [so](https://github.com/ravimohan1991/KarmaEngine/blob/5925a8efe9f5738d80a543fa8268ba1b14fdf905/Karma/src/Karma/Renderer/Shader.cpp#L30-L46)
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

Next thing that the programmer may note is how a backend renderer is initialized. For Vulkan the example is present in [KarmaGuiVUlkanHandler.cpp](https://github.com/ravimohan1991/KarmaEngine/blob/5925a8efe9f5738d80a543fa8268ba1b14fdf905/Karma/src/Karma/KarmaGui/KarmaGuiVulkanHandler.cpp#L1199)
```C++
bool KarmaGuiVulkanHandler::KarmaGui_ImplVulkan_Init(KarmaGui_ImplVulkan_InitInfo* info)
{
	KarmaGuiIO& io = KarmaGui::GetIO();
	KR_CORE_ASSERT(io.BackendRendererUserData == nullptr, "Already initialized a renderer backend!");

	// Setup backend capabilities flags
	KarmaGui_ImplVulkan_Data* backendData = new KarmaGui_ImplVulkan_Data();

        ...

        io.BackendRendererUserData = (void*)backendData;
	io.BackendRendererName = "Vulkan_Got_Back";
	io.BackendFlags |= KGGuiBackendFlags_RendererHasVtxOffset;  // We can honor the ImDrawCmd::VtxOffset field, allowing for large meshes.

	...

	return true;
}
```
Amongst many stuff, we instantiate ```backendData``` in the routine which gets assigned to ```io.BackendRendererUserData``` and this is the very same stuff that gets queried in several places for rendering Karma's mesas (or UI). For instance, [here](https://github.com/ravimohan1991/KarmaEngine/blob/5925a8efe9f5738d80a543fa8268ba1b14fdf905/Karma/src/Karma/KarmaGui/KarmaGuiMesa.cpp#L180)
```C++
void KarmaGuiMesa::DrawContentBrowser(const std::function< void(std::string) >& openSceneCallback)
{
        ...
	KarmaGui_ImplVulkan_Data* backendData = KarmaGui::GetCurrentContext() ? (KarmaGui_ImplVulkan_Data*)io.BackendRendererUserData : nullptr;
        ...
}
```
or [here](https://github.com/ravimohan1991/KarmaEngine/blob/5925a8efe9f5738d80a543fa8268ba1b14fdf905/Karma/src/Karma/KarmaGui/KarmaGuiMesa.cpp#L253)
```C++
void KarmaGuiMesa::Draw3DModelExhibitorMesa(std::shared_ptr<Scene> scene)
{
        ...
        if (RendererAPI::GetAPI() == RendererAPI::API::Vulkan)
	{
		KarmaGui_ImplVulkan_Data* backendData = KarmaGui::GetCurrentContext() ? (KarmaGui_ImplVulkan_Data*)io.BackendRendererUserData : nullptr;
		KarmaGui_ImplVulkan_Image_TextureData* mesaDecalElement = backendData->mesaDecalDataList.at(1);
		aboutImageTextureID = (KGTextureID)mesaDecalElement->TextureDescriptorSet;
		width = mesaDecalElement->width;
		height = mesaDecalElement->height;
	}
        ...
}
```
Basically any code of the sort ```if (RendererAPI::GetAPI() == RendererAPI::API::Vulkan)``` if present in the should-be agnostic classes like [```KarmaGuiMesa```](https://github.com/ravimohan1991/KarmaEngine/blob/Karma-ui-dev/Karma/src/Karma/KarmaGui/KarmaGuiMesa.h) means something is not being done in right manner. From SOLID principles, clearly ```KarmaGuiMesa``` should only be dealing with designing mesas and not worrying about what kind of ```RendererAPI``` is being used. That is the job for our class ```KarmaGuiRenderer```.

We look at the code again
```C++
void KarmaGuiMesa::DrawContentBrowser(const std::function< void(std::string) >& openSceneCallback)
{
        ...
	KarmaGui_ImplVulkan_Data* backendData = KarmaGui::GetCurrentContext() ? (KarmaGui_ImplVulkan_Data*)io.BackendRendererUserData : nullptr;
        ...
}
```
where the struct ```KarmaGui_ImplVulkan_Data``` is used. With the introduction of ```OpenGL```, a struct like ```KarmaGui_ImplOpenGL3_Data``` shall be needed in the routine. Seems like [multiple inheritance](https://en.wikipedia.org/wiki/Multiple_inheritance) is the way to go forward.

The idea here is to refocus the logic flow using multiple inheritance concept. We are using this inclusive method because
1. We may have to deal with lesser refactoring.
2. Based on the class, agnostic or renderer specific, appropriate polymorphism can be done.

So we define a ```struct``` like [so](https://github.com/ravimohan1991/KarmaEngine/blob/5b091832d44f6aa2413bda0e5625427b3c3694f3/Karma/src/Karma/KarmaGui/KarmaGuiRenderer.h#L11-L17)
```C++
struct KarmaGuiBackendRendererUserData : public KarmaGui_ImplOpenGL3_Data, public KarmaGui_ImplVulkan_Data
{
	KGTextureID GetTextureIDAtIndex(uint32_t index);
	uint32_t GetTextureWidthAtIndex(uint32_t index);

	uint32_t GetTextureHeightAtIndex(uint32_t index);
};
```
represented by the following flow-chart

![image](https://user-images.githubusercontent.com/2173654/220222323-82d983ec-520e-4a63-94c8-cdfb4bac2adf.png)

showing the **refocusing** design, in the sense that, whenever agnostic class, for instance ```KarmaGuiMesa``` needs to draw a mesa, the abstraction [```KarmaGuiBackendRendererUserData```](https://github.com/ravimohan1991/KarmaEngine/blob/5b091832d44f6aa2413bda0e5625427b3c3694f3/Karma/src/Karma/KarmaGui/KarmaGuiRenderer.h#L11-L17) can be used.

In the commits [5b09183](https://github.com/ravimohan1991/KarmaEngine/commit/5b091832d44f6aa2413bda0e5625427b3c3694f3) and [6e1a8f](https://github.com/ravimohan1991/KarmaEngine/commit/6e1a8f33355530fb6ec1bf8ef933ee0361e3c5a3) we have combined ```Vulkan``` backend, with the hope of including ```OpenGL``` and/or ```Metal``` etc in the future, of ```KarmaGui``` to ```KarmaGuiRenderer```.