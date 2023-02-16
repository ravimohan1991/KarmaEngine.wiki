Karma is all about dealing with abstractions and their specialized implementations. This is the joy of multi-platform happy code. The programmer needs to put on agnostic and specialized implementation hats, if working in the entirety. We start with Karma's state [5925a8e](https://github.com/ravimohan1991/KarmaEngine/tree/5925a8efe9f5738d80a543fa8268ba1b14fdf905). Dear ImGui has been completely acquired, in the sense that members have been renamed with Karma's convention. Rendering is working with Vulkan renderer and Pranjal editor is looking like so

<img width="1440" alt="Screenshot 2023-02-15 at 15 45 40" src="https://user-images.githubusercontent.com/2173654/218999401-fe78d0e1-7bff-45ca-a0ab-cb6ab2ce31aa.png">

Aim is to catch up to this state using OpenGL renderer.