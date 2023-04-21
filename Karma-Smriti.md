Memory management (RAM) is indispensable for a modern game engine. In the spirit of Jason Gregory's writing, even the most efficient algorithm, 
coded with the utmost care, can be brought to its knees if, in effect, right memory management is not done. In Karma, the part of the engine that deals with memory management is Smriti. First we understand the meaning of memory management, in the context of game engines, and after that we shall see Karma's take on the subject.

Let me provide a technical incentive for why a memory management scheme is required for game engine. Imagine (since I haven't made the game yet don't quote me on these figures) a level loaded with about 50,000 Actors, out of which, let me estimate, 20% are the non persistent ones. That would imply 10,000 Actors are created and destroyed on the fly within time period ranging from few seconds to tens of seconds. If the game is played for 600 seconds, the non persistent objects would have been created and destroyed for about 6,00,000 or more times. In this context, using C++'s ```new``` and ```delete``` operators for Actor instantiation and relieving becomes costly, because of kernel level context switching, which one can optimize with specific needs in mind.







## References
* [Game Engine Architecture (Second Edition)](https://www.gameenginebook.com/), section 5.2, page 205
* [GDC Talk by Aaron MacDougall](https://gdcvault.com/play/1023309/Building-a-Low-Fragmentation-Memory)