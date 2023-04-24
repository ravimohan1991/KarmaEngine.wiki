Memory management (RAM) is indispensable for a modern game engine. In the spirit of Jason Gregory's writing, even the most efficient algorithm, 
coded with the utmost care, can be brought to its knees if, in effect, right memory management is not done. In Karma, the part of the engine that deals with memory management is Smriti. First we understand the meaning of memory management, in the context of game engines, and after that we shall see Karma's take on the subject.

Let me provide a technical incentive for why a memory management scheme is required for game engine. Imagine (since I haven't made the game yet don't quote me on these figures) a level loaded with about 50,000 Actors, out of which, let me estimate, 20% are the non persistent ones. That would imply 10,000 Actors are created and destroyed on the fly within time period ranging from few seconds to tens of seconds. If the game is played for 600 seconds, the non persistent objects would have been created and destroyed for about 6,00,000 or more times. In this context, using C++'s ```new``` and ```delete``` operators for Actor instantiation and relieving becomes costly, because of kernel level context switching, which one can optimize with specific needs in mind. So the idea is to allocate a large chunk of contiguous memory in the beginning, using usual allocation for one time, and then allow Actor allocation in user mode without using the context switching. One can easily enough write a custom allocators for the purpose.

Closely related perk of this scheme is that we can track all the Actors so spawned in the level and can do iterations and whatnot collective operations on them.

### Pool Allocations
A very useful utility to facilitate memory management is ```PoolAllocators```. In this scheme lot of small blocks of memory, of same size ?, are assigned during the engine startup. This may be useful for the allocation/deallocation of matrices, or iterators, or links of linked lists, or ```Objects```. Following UE's architecture, we will be allocating ```UObjects``` from object pool ```FUObjectAllocator```.

However by the repeated allocation and deallocation of resources of _different sizes_ leads to, what I'd like to call, ```erosion``` of the block. 

<img width="1131" alt="Screenshot 2023-04-21 at 09 01 41" src="https://user-images.githubusercontent.com/2173654/233534626-1207187e-17b1-4b71-a324-30d9d7996b56.png">

(Image taken from Jason Gregory's Game Engine Architecture book)


Next, the concept of memory alignment becomes inevitable in the discussion. 

 









## References
* [Game Engine Architecture (Second Edition)](https://www.gameenginebook.com/), section 5.2, page 205
* [GDC Talk by Aaron MacDougall](https://gdcvault.com/play/1023309/Building-a-Low-Fragmentation-Memory)
* [Game Memory written by Zachary](https://github.com/zacharypetersen1/cppGameMemorySystem)
* [GDC Talk by Christian Gyrling](https://www.gdcvault.com/play/1022186/Parallelizing-the-Naughty-Dog-Engine)
* [Are we out of memory?](https://web.archive.org/web/20190719084243/http://www.swedishcoding.com/2008/08/31/are-we-out-of-memory/) article by Christian Gyrling