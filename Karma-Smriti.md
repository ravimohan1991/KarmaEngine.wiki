Memory management (RAM) is indispensable for a modern game engine. In the spirit of Jason Gregory's writing, even the most efficient algorithm, 
coded with the utmost care, can be brought to its knees if, in effect, right memory management is not done. In Karma, the part of the engine that deals with memory management is Smriti. First we understand the meaning of memory management, in the context of game engines, and after that we shall see Karma's take on the subject.

Let me provide a technical incentive for why a memory management scheme is required for game engine. Imagine (since I haven't made the game yet don't quote me on these figures) a level loaded with about 50,000 Actors, out of which, let me estimate, 20% are the non persistent ones. That would imply 10,000 Actors are created and destroyed on the fly within time period ranging from few seconds to tens of seconds. If the game is played for 600 seconds, the non persistent objects would have been created and destroyed for about 6,00,000 or more times. In this context, using C++'s ```new``` and ```delete``` operators for Actor instantiation and relieving becomes costly, because of kernel level context switching, which one can optimize with specific needs in mind. So the idea is to allocate a large chunk of contiguous memory in the beginning, using usual allocation for one time, and then allow Actor allocation in user mode without using the context switching. One can easily enough write a custom allocators for the purpose.

Closely related perk of this scheme is that we can track all the Actors so spawned in the level and can do iterations and whatnot collective operations on them.

### Pool Allocations
A very useful utility to facilitate memory management is ```PoolAllocators```. In this scheme lot of small blocks of memory, of same size ?, are assigned during the engine startup. This may be useful for the allocation/deallocation of matrices, or iterators, or links of linked lists, or ```Objects```. Following UE's architecture, we will be allocating ```UObjects``` from object pool ```FUObjectAllocator```.

However by the repeated allocation and deallocation of resources of _different sizes_ leads to, what I'd like to call, ```erosion``` of the block. 

<img width="1131" alt="Screenshot 2023-04-21 at 09 01 41" src="https://user-images.githubusercontent.com/2173654/233534626-1207187e-17b1-4b71-a324-30d9d7996b56.png">

(Image taken from Jason Gregory's Game Engine Architecture book)

### Memory Alignment
Next, the concept of memory alignment becomes inevitable in the discussion. Many modern processors can only read and right properly aligned blocks of data. Even if not so, a good practice is to keep the natural alignment in mind while working with data structures. The alignment of a data object refers to the connection between the address of the data object and size of the object. The data is aligned if the address is some multiple of size. Hence
*  an object with one byte alignment resides at any memory address
*  an object with two bytes alignment resides at even memory address (with least significant nibble is 0x0, 0x2, 0x4, 0x6, and so on)
*  an object with four bytes alignment resides at address which is multiple of four (with least significant nibble is 0x0, 0x4, 0x8, and 0xC)
*  an object with sixteen bytes alignment resides at address which is multiple of sixteen (with least significant nibble being 0x0) 

All the efficient memory allocators should be able to return aligned memory blocks. This is what I will show for [```UObjectAllocator```](https://github.com/ravimohan1991/KarmaEngine/blob/78872aa79f87ab831c8d8c3950e1046d86b2400e/Karma/src/Karma/Core/UObjectAllocator.h), which is a variable pool allocator (variable because memory blocks could be of variable size). The pool is initialised with the [code](https://github.com/ravimohan1991/KarmaEngine/blob/78872aa79f87ab831c8d8c3950e1046d86b2400e/Karma/src/Karma/Core/UObjectAllocator.cpp#L24)
```C++
void FUObjectAllocator::Initialize(uint8_t* pMemoryStart, size_t elemetSizeBytes, size_t numberOfElemets)
{
	m_PermanentObjectPoolSize = (int32_t) (elemetSizeBytes * numberOfElemets);
	m_PermanentObjectPool = pMemoryStart;
	m_PermanentObjectPoolTail = m_PermanentObjectPool;
	m_PermanentObjectPoolExceededTail = m_PermanentObjectPoolTail;

	KR_CORE_INFO("Prepared a memory pool of {0} bytes for {1} UObjects' allocation", m_PermanentObjectPoolSize, numberOfElemets);
}
```
where ```pMemoryStart``` is the pointing to the beginning of contiguous memory block, allocated by ```malloc``` like [so](https://github.com/ravimohan1991/KarmaEngine/blob/78872aa79f87ab831c8d8c3950e1046d86b2400e/Karma/src/Karma/Core/TrueCore/KarmaSmriti.cpp#L25-L28), reserved just for this pool allocator.

 









## References
* [Game Engine Architecture (Second Edition)](https://www.gameenginebook.com/), section 5.2, page 205
* [GDC Talk by Aaron MacDougall](https://gdcvault.com/play/1023309/Building-a-Low-Fragmentation-Memory)
* [Game Memory written by Zachary](https://github.com/zacharypetersen1/cppGameMemorySystem)
* [GDC Talk by Christian Gyrling](https://www.gdcvault.com/play/1022186/Parallelizing-the-Naughty-Dog-Engine)
* [Are we out of memory?](https://web.archive.org/web/20190719084243/http://www.swedishcoding.com/2008/08/31/are-we-out-of-memory/) article by Christian Gyrling