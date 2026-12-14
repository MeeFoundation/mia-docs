---
status: proposed
date: 2026-12-09
---
# Things that are not members are named by text, kept apart by who named them, and found again by autocompletion

> Proofread by Max.

## Context and Problem Statement

A pod is often about something: a cat, a car, a clinic, a relative who doesn't use the app. Facts about that thing are spread across pods, notes, forms and chats. To link them, the pod ontology gives each such thing a [subject](../language/subject.md) in the RDF sense: an instance of a type, with a URI of its own, such as an instance of *cat* named Ginger. Mentions of Ginger in three pods then point to the same cat, and the app knows what Ginger is without asking anyone.

Members already have such identifiers. Alice and Bob are [Mee Identities](../language/mee-identity.md): an identifier is created when an invitation is accepted, at no cost to the user. Nothing comparable happens for Ginger, since cats aren't invited into pods. The question is where a thing's subject comes from when it isn't a member: who creates it, with which type, and through which screens.

**Example:** Alice creates a pod for her cat Ginger's vet visits. Later she writes about Ginger in a note in her "Home" pod, and mentions her in a chat with Bob. Bob also has a cat called Ginger, a different cat. The app should treat Alice's three mentions as one cat and keep Bob's Ginger apart.

This ADR covers things that aren't members. A member's own identifier is unchanged.

## Decision Drivers

* **The app works without AI.** The assistant is opt-in, and the user may ignore every recommendation. What the app does must hold with no model running.
* **Naming a thing costs the user no extra screens.** A user names dozens to thousands of things across thousands of possible types. A registry of cats, cars and friends that the user must keep up by hand is a cost few will pay.
* **Mentions of one thing point to the same thing, app-wide.** This is the minimum a solution must meet, whether or not the identifier carries a type.
* **Equal names for different things stay apart.** Alice's daughter Sofia and Bob's daughter Sofia are two people.
* **A name is not the same for every member.** Alice's "My sister" is Bob's "Alice's sister", so a title one member gives can't simply be shown to another.
* **Effort fits the MVP.** The team wants a working product soon, and the choice should leave room to do better later.

## Considered Options

1. The user creates each subject by hand: picks a type, names the instance, and manages the set.
2. Names, aliases and autocompletion: a thing is named by text, kept apart by who named it, and offered again as the user types.
3. Option 2, plus on-device entity recognition that derives typed subjects from the text.

## Decision Outcome

Chosen option: **option 2, names, aliases and autocompletion**. It meets every driver at the effort the MVP allows. It gives most of the behaviour a subject gives, as the user sees it, for a small part of the work. Option 1 fails the no-extra-screens driver. Option 3 is deferred: it is months of work, and nobody knows yet whether it would beat option 2.

What the user sees:

* **A thing is named where the user already writes.** The places a pod carries a name are its title and its user tags. No screen asks for a type, and no registry of things exists for the user to manage.
* **The namer keeps things apart.** A name belongs to the member who gave it: Alice's "Ginger" and Bob's "Ginger" are different things, as `alice:ginger` and `bob:ginger` would be. That gives every name an app-wide identity without a type.
* **Autocompletion makes later mentions point to the same thing.** As Alice types "Gin", the app offers the Gingers she has already written anywhere: a pod title, a tag, a note, a chat or a form. It shows where each comes from, so she can choose "Ginger from Vet visits". Picking one reuses that name instead of starting a new one. The search combines exact text with similarity of meaning, and the user's own names rank above others.
* **Each member may give a shared pod's title an alias of their own.** When Alice shares "My sister" with Bob, Bob may rename it "Alice's sister" for himself. Both names refer to the same thing, and Alice sees no change.

What the app no longer knows: what type a thing is. Without the assistant, the app can't tell that Ginger is a cat. With the assistant, a model reads the context and usually can. The app's own logic sees the name as opaque text that it links but doesn't interpret.

A later move from option 2 to option 3 stays possible: names already written are the input entity recognition would work from.

### Consequences

* Good, because naming a thing takes no screens beyond the title, tag or text the user is already writing.
* Good, because the registry of things is implicit: it is whatever the user has written, and nobody maintains it.
* Good, because the namer keeps Alice's Ginger apart from Bob's, so equal names from different members never merge.
* Good, because it works with the assistant off, and the assistant only adds understanding on top.
* Good, because search over text and meaning is well understood and cheap to run on a device.
* Bad, because a thing has no type the app can read. Anything that depended on a thing's type has to find another way: for example, recommending cat forms because a pod is about a cat. Category tags remain for that.
* Bad, because matching is approximate. A typo or another spelling makes a second name for the same thing until the user picks the right one. One member who names two different cats "Ginger" gets one name for both.
* Bad, because the decision moves away from the pod ontology's model, where a thing a pod is about is a typed instance with its own URI.
* Bad, because if "user has no central screen to manage the list of subjects" holds, then there's no unified way for mass edits, like renaming "Husband John" to "Ex-husband John".

## Validation

* No flow in the app asks the user to choose a type in order to name a thing, and no screen manages a list of things.
* With the assistant off, a user can name a thing in one pod and reach it again from another through autocompletion.
* Two members who use the same name for different things see them as different, both in autocompletion and in search.

## Pros and Cons of the Options

### 1. The user creates each subject by hand

The user creates a pod, taps a subject field, and finds it empty. A plus button opens a screen to choose a type out of thousands, then a screen to name the instance, possibly with fields the type requires. Then the user returns to the pod and selects the new subject. Separate screens manage the result: a car is sold, a friend is no longer a friend.

* Good, because every thing gets a stable, typed URI, and links across pods are exact.
* Good, because the app knows each thing's type without AI, so it can recommend forms by type.
* Good, because it matches the pod ontology's model as written.
* Neutral, because the effort is front-loaded: once a user has entered their first thousand or so things, new ones become rare.
* Bad, because every new thing costs several screens, and onboarding is worst of all: a new user has to create everything before using it.
* Bad, because the user must maintain a registry of cats, cars and people that isn't a pod and has no place among pods.
* Bad, because even as an optional mode beside option 2, the registry and its screens would still have to be built and kept up.
* Bad, because it can cause problems with transition states like "Create Bob -> Make a claim about Bob in the Pod -> Bob joins Pod" - no we have Bob mee-identity and Bob as created with URI, and it is unclear if they should be merged.
* Bad, because situations about B making a claim about A's uri:Ginger, and then A leaves, and B has a chunk of A's ontology and URI collection. Claiming outside of your own ontology makes it 'infectious' as it spreads across users in opaque manner.

### 2. Names, aliases and autocompletion

Described under Decision Outcome.

* Good, because naming costs no extra screens.
* Good, because it gives most of the behaviour subjects give, as a user observes it, for a small part of the effort.
* Good, because it works without AI.
* Good, because it can grow into option 3 later.
* Neutral, because the registry of names is implicit.
* Bad, because the app doesn't know a thing's type (but can still probabilistically infer one: 'A->:petFoodBrand = Acana' -> 'A->:Animal').
* Bad, because matching is approximate: typos and variant spellings make extra names, and one namer's equal names merge.
* Bad, because cross-user naming remains problematic: for a family of three - A, B, C, A's "My Daughter C" and B's "My Daughter C" are not the same entity, and there's no matching mechanism at the moment. B is left with the only option to pick "[A's] My Daughter C".

### 3. Option 2, plus on-device entity recognition

On top of option 2, the device recognizes named entities in what the user writes, works out that "Ginger" is probably a cat, and keeps a typed subject for her. Every step would run on the device, with no assistant. Models for each step exist and run there today: entity recognition, embeddings for entity names, and an encoder that judges whether two mentions are the same entity.

* Good, because it covers part of what option 2 leaves uncovered: things get types again, and the app can use them.
* Good, because it comes closest to the pod ontology's model.
* Bad, because quality is uncertain at the scale of one user's data. Such pipelines typically reach about 70% confidence, and 85% with tuning; beyond that each step is hard, most of all for entities with little text. Ginger may appear in only one or two notes. Two cats both named Ginger, both described as cats, are very hard to tell apart.
* Bad, because the derived subjects are only as good as the derivation, with no guarantee it is good.
* Bad, because it is months of work, and it remains a hypothesis until built and measured.

## More Information

Option 3 is deferred, not rejected. It may be revisited in a year or two, with more resources and with option 2's data to measure against.

### Open questions

* Is a name kept as text only, or does the app create an opaque entity behind it the first time it is entered, so that later picks link to that entity? Both look the same to the user. The pod ontology and the app's spec decide.
* How does Bob's alias record that it renames Alice's title, so that both resolve to the same thing?
* Which parts of the pod ontology name a thing by URI, and what replaces that? Candidates are what a form is about and whose life a space holds. This is for the ontology to settle.
* Claims about a person who isn't on the app hit the same problem as Ginger. Do they follow this decision, or does such a person get an identifier of their own?
* How do pod spaces, which hold the life of a person, organization or pet, relate to names under this decision?
