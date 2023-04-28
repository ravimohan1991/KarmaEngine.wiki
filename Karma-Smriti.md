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
Next, the concept of memory alignment becomes inevitable in the discussion. Many modern processors can only read and right properly aligned blocks of data (anchored on specific addresses _boundary_). Even if not so, a good practice is to keep the natural alignment in mind while working with data structures. The alignment of a data object refers to the connection between the address of the data object and size of the object. The data is aligned if the address is some multiple of size. Hence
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

Next, ```m_PermanentObjectPoolTail``` is the pointer keeping track of the free part of the reserved memory pool. Allocation or deallocation of [```UObjects```]() is basically the manipulation of ```m_PermanentObjectPoolTail``` which is what we are going to discuss next.

Consider the [code](https://github.com/ravimohan1991/KarmaEngine/blob/78872aa79f87ab831c8d8c3950e1046d86b2400e/Karma/src/Karma/Core/UObjectAllocator.cpp#L57-L93)
```C++
UObjectBase* FUObjectAllocator::AllocateUObject(int32_t Size, int32_t Alignment, bool bAllowPermanent)
{
	// Force alignment to minimal of 16 bytes
	Alignment = FMath::Max(16, Alignment);
	UObjectBase* Result = nullptr;

	bAllowPermanent &= m_PermanentObjectPool != nullptr;

        ...
	const bool bPlaceInPerm = bAllowPermanent && (Align(m_PermanentObjectPoolTail, Alignment) + Size) <= (m_PermanentObjectPool + m_PermanentObjectPoolSize);// is memory available?

	// Use object memory pool for objects disregarded by GC (initially loaded ones). This allows identifying their
	// GC status by simply looking at their address.
	if (bPlaceInPerm)
	{
		// Align current tail pointer and use it for object. 
		uint8_t* AlignedPtr = Align(m_PermanentObjectPoolTail, Alignment);
		// Update tail pointer.
		m_PermanentObjectPoolTail = AlignedPtr + Size;
		Result = (UObjectBase*)AlignedPtr;
		if (m_PermanentObjectPoolExceededTail < m_PermanentObjectPoolTail)
		{
			m_PermanentObjectPoolExceededTail = m_PermanentObjectPoolTail;
		}
	}

	...
	return Result;
}
```
Following UE's methodology, we are using minimum alignment of 16 bytes. Then we check if enough space is present in the memory block pool via line

```
const bool bPlaceInPerm = bAllowPermanent && (Align(m_PermanentObjectPoolTail, Alignment) + Size) <= (m_PermanentObjectPool + m_PermanentObjectPoolSize);
```

Here, ```Align()``` is the function that returns the a value to the nearest higher multiple of 'Alignment', which must be a power of two, defined like [so](https://github.com/ravimohan1991/KarmaEngine/blob/78872aa79f87ab831c8d8c3950e1046d86b2400e/Karma/src/Karma/Core/UObjectAllocator.h#L68)
```C++
template <typename T>
FORCEINLINE constexpr T Align(T Val, uint64_t Alignment)
{
	KR_CORE_ASSERT(TIsIntegral<T>::Value || TIsPointer<T>::Value, "Align expects an integer or pointer type");

	return (T)(((uint64_t)Val + Alignment - 1) & ~(Alignment - 1));
}
```
Let me try to explain what we are doing here practically. First we note that whatever ```Alignment``` (powers of two), say 8, we want, ```Alignment - 1``` (7) represents all the bits (less significant) set till N (where 2^N = ```Alignment```, also N starts from 0), which in our example would be ```0000111```. Furthermore ```Alignment - 1```'s bitwise negation (~), ```1111000```, would set all the bits (more significant) till N only and lest significant bits will be unset. Now ```Val``` + ```Alignment - 1``` shoots up the ```Val``` till some multiple of ```Alignment``` plus some extra. Note that this extra is pushed in the least significant portion that we can weed off by ANDing with ~```Alignment - 1```.

Once this is understood, we see that in the code, we check if the ```m_PermanentObjectPoolTail```'s aligned increment (which is some boundary address within the pool) plus the size of the ```UObject``` is within the preallocated pool. If yes
```C++
uint8_t* AlignedPtr = Align(m_PermanentObjectPoolTail, Alignment);

// Update tail pointer.
m_PermanentObjectPoolTail = AlignedPtr + Size;
Result = (UObjectBase*)AlignedPtr;
```
we do the following
* store the aligned address value (boundary) in ```AlignedPtr```
* shift the ```m_PermanentObjectPoolTail``` by ```Size``` marking the fillup of the pool

Schematically the figure below demonstrates the allocation

![image](https://user-images.githubusercontent.com/2173654/235067197-dae523b7-043c-4f8f-9c16-d9760e97e266.png)

Finally typecast is done to [```UObjectBase```](https://github.com/ravimohan1991/KarmaEngine/blob/78872aa79f87ab831c8d8c3950e1046d86b2400e/Karma/src/Karma/Core/UObjectBase.h) and the corresponding value is returned. This is what KarmaSmriti and rest of the memory system deals with, i.e from initialization of pool allocator to actual ```UObjectBase``` pool allocations.

We still need to take care of the proper initialization of the ```UObjectBase```, for instance calling relevant constructors and all that.




## References
* [Game Engine Architecture (Second Edition)](https://www.gameenginebook.com/), section 5.2, page 205
* [GDC Talk by Aaron MacDougall](https://gdcvault.com/play/1023309/Building-a-Low-Fragmentation-Memory)
* [Game Memory written by Zachary](https://github.com/zacharypetersen1/cppGameMemorySystem)
* [GDC Talk by Christian Gyrling](https://www.gdcvault.com/play/1022186/Parallelizing-the-Naughty-Dog-Engine)
* [Are we out of memory?](https://web.archive.org/web/20190719084243/http://www.swedishcoding.com/2008/08/31/are-we-out-of-memory/) article by Christian Gyrling