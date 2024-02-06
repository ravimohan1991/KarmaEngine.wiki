The pseudo code for incrementing the iterator during the Actor iteration

<img width="744" alt="Screenshot 2024-02-07 at 03 38 33" src="https://github.com/ravimohan1991/KarmaEngine/assets/2173654/ba7b4735-772c-4615-aa9a-bb167bfa261f">

Usage:

```C++
for (TActorIterator<AActor> ActorItr(testWorld); ActorItr; ++ActorItr)
{
	// print name
	//KR_INFO("Iterating over actor: {0}", (*ActorItr)->GetName());
}
```