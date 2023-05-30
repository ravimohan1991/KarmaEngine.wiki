The ```UClass``` class of Unreal Engine has evolved from unreal script specific [state](https://github.com/ravimohan1991/ChatDiamond/blob/7a7457aae9e4060ac002374b9fd1b0e5adcdd37a/UTNativeEssentials/Core/Inc/UnClass.h#L508), in 1999, to, what I'd like to call ```UObject``` instance specific meta [class](https://github.com/EpicGames/UnrealEngine/blob/407acc04a93f09ecb42c07c98b74fd00cc967100/Engine/Source/Runtime/CoreUObject/Public/UObject/Class.h#LL2575C20-L2575C20), i.e a container of ```UObject``` information used for generating reflection system, in 2023. I have witnessed the transition from unreal script to native C++ code and blueprints and, hopefully in the future, back to scripting (verse).  The structure of ```UClass``` has transitioned accordingly to serve as the container of the metadata for ```UObject```.

On diving into the low level workings, several historical remains for instance ```InClassFlags``` and ```UObject``` hierarchy (```SuperClass``` or ```SuperField```) can be found indicating how the basic functionality of ```UClass``` has remained invariant during the transition.

### UField
This is the base class of reflection data objects. Basic functionality, for now, includes finding the owner class (from chain of outers) of the ```UObject``` and having linked list ```UField``` type of data member.

### UStruct
Base class of all ```UObjects``` types that contain fields. This class contains the information [```m_PropertiesSize```](https://github.com/ravimohan1991/KarmaEngine/blob/e28b94c4ada53a9f76f8b1bb7968640cc03e4161/Karma/src/Karma/Core/Class.h#L86), size of ```UObject``` in bytes, and the memory alignment of the object.

```UClass``` is the child class of ```UStruct``` which is used for the generation and maintenance of class hierarchy
