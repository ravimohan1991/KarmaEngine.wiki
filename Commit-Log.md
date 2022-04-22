Here I will try log all the commits (related to Karma Engine) done in the repository along with references as long as required or I feel the need.

* [Project setup with engine-application structure](https://github.com/ravimohan1991/KarmaEngine/commit/67b4aa4b065a3d825f9893bd7ed630d988ef8e38): The
project setup is mentioned in The Cherno's [tutorial](https://youtu.be/KG8cAGvn9d4) and partly in 
Travis Vroman's live stream [video](https://youtu.be/3lwC5WgcNDk).

* [Added Karma entry point](https://github.com/ravimohan1991/KarmaEngine/commit/faf91175ebed5c66e17307ac71c80f6fa78461b8): Setting up an entry point is nicely explained in The Cherno's [tutorial](https://youtu.be/meARMOmTLgE). 

* [Added logging system (spdlog)](https://github.com/ravimohan1991/KarmaEngine/commit/989e8ffef70dde2b1b5227994b3446bdd3e8ca34): Added logging system ([spdlog](https://github.com/gabime/spdlog)) as explained by The Cherno's [tutorial](https://youtu.be/dZr-53LAlOw).

* [Transition from VS to premake build system](https://github.com/ravimohan1991/KarmaEngine/commit/4bd9ca85daedca41c621badea5c28cb69d72e863): Transformed Karma's build system from Visual Studio to that of Premake as explained in The Cherno's [tutorial](https://youtu.be/sULV3aB2qeU). Added Visual Studio files project files in gitignore (see [here](https://github.com/ravimohan1991/KarmaEngine/commit/4bd9ca85daedca41c621badea5c28cb69d72e863#diff-bc37d034bad564583790a46f19d807abfe519c5671395fd494d8cce506c42947) and [here](https://github.com/ravimohan1991/KarmaEngine/commit/8f1486fe79b35394f3ead89356ded610fcee1607#diff-bc37d034bad564583790a46f19d807abfe519c5671395fd494d8cce506c42947)).

* [Added Linux compatible entry point](https://github.com/ravimohan1991/KarmaEngine/commit/cfadad34b94c4c6154fee51ff16f514d3c2b511e): Karma is now Linux ready for development and running! For development use [Codelite](https://codelite.org/).

* [Added Event system](https://github.com/ravimohan1991/KarmaEngine/commit/57934f89df902152229700afb474fb7864f0031d): Event system to register key press, mouse movement and scrolling has been added. I followed The Cherno's [event planning](https://youtu.be/5mlziHwq90k) and [tutorial](https://youtu.be/xnopUoZbMEk).

* [Added Karma window for Windows platform](https://github.com/ravimohan1991/KarmaEngine/commit/1b65e70f5c9d45a78909bec895a1bcd32faa9de4): GLFW window system added to Karma as done in The Cherno's [tutorial](https://youtu.be/88dmtleVywk). Works on both Linux and Windows (as GLFW itself is cross platform). May need to add cross platform layer in Karma.

* [Added window events](https://github.com/ravimohan1991/KarmaEngine/commit/9394e91dd205fec1856a4ffe160c8bc27da06ed7): Link between event system and window system is established. Based on The Cherno's [tutorial](https://youtu.be/r74WxFMIEdU). 

* [Added Layers to Karma](https://github.com/ravimohan1991/KarmaEngine/commit/9d669136e6a43ddcff8de446bdecfef04faec75a): Using The Cherno's [tutorial](https://youtu.be/_Kj6BSfM6P4) Layers are implemented in Karma for scene rendering, UI and other related engine logic.

* [Added assertions for debug and release config](https://github.com/ravimohan1991/KarmaEngine/commit/d58b8ad0f727274b924edea7a03eccc0f053e116): See [here](https://github.com/ravimohan1991/KarmaEngine/wiki/Assertions).

* [Added ImGui layer](https://github.com/ravimohan1991/KarmaEngine/commit/4c3fa1065e9470198f8120b6af01d918193aff2b): Introduced a hacky way to render ImGui's demowindow in the Karma's window. Based on The Cherno's [video](https://youtu.be/st4lgNI6_F4).

* [Events for ImGui layer (on Windows)](https://github.com/ravimohan1991/KarmaEngine/commit/8cfaedf75c6c5b6bb107b1e886bcae4f4e68e3a4): ImGui layer now responds to the input and behaves accordingly (scrolling, displaying sub menus and registering key inputs for writing texts). Based on The Cherno's [video](https://youtu.be/yBP1gSbQPPM).

* [Added inputpolling for Windows](https://github.com/ravimohan1991/KarmaEngine/commit/0ae65b4b379ad74e5e4dfb932ee1de8660453b57): Now we can query Karma to check if a particular key is pressed or not. Based on The Cherno's [video](https://youtu.be/yuhNj8yGDJQ).

* [Windows postbuild fixed for Karma.dll ](https://github.com/ravimohan1991/KarmaEngine/commit/135059f23980f9e37f9204df6c301e9991d0e1e0): I don't quite understand how it fixes the error. See The Cherno's [video](https://youtu.be/h0OgLT6KJi8?list=PLlrATfBNZ98dC-V-N3m0Go4deliWHPFwT&t=938).