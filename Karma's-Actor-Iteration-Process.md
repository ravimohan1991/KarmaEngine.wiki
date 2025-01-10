The pseudo code for incrementing the iterator during the Actor iteration

<img width="739" alt="Screenshot 2024-02-07 at 03 50 29" src="https://github.com/ravimohan1991/KarmaEngine/assets/2173654/b65d1b6b-61a5-4897-ad41-6222f38ae91a">

Note: There is a return keyword in the actorLevel == localCurrentWorld.PersistentLevel heuristic else (heuristically speaking, pun intended) the increment will always assign null to m_CurrentActor.

Usage:

```C++
for (TActorIterator<AActor> ActorItr(testWorld); ActorItr; ++ActorItr)
{
	// print name
	// KR_INFO("Iterating over actor: {0}", (*ActorItr)->GetName());
}
```