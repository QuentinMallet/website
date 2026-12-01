+++
title = "Judge based misadventures"
date = 2026-10-20
description = "different prompts for different costs and quality analysis"
+++

So, last week I recounted my many judge-based misconception-induced misadventures. As I'm wont to say, you can't make omelettes without getting some eggs on your face every now and then.

Initial idea was that not all prompts are created equal: updating a CargoHash for a derivation has nothing to do in complexity with auditing a KMS abstraction library, and both fit in a similar length prompt (don't forget to add "make no mistakes"). Many tasks I do often have skill files attached, so those gave me an initial taxonomy, and SPC gives direction: too much variance inside one category means it should get a good looking at to decide whether to split it.

Well, turns out that I had some more omelette precursors on collision courses. I had also greatly overestimated the amount and diversity of delegations I'd actually end up using (from lmy point of view). Mostly reusing the same core stack with some variations across projects and working globally on implementing compliance controls, automating devsecops tasks and other cybersecurity bread and butter doesn't produce a lot of variety.

Except I ended up with more than a thousand and a half {task_class, model} tuples. Because I didn't want to settle on a fixed taxonomy and instead hoped that with appropriate prompting, model families would use the same vocabulary when describing their task classes. Filled with confidence from my pragmatic decision of ridding myself of the judge I kept throwing eggs upwards: eventually, I'll have enough data to collapse everything in a few clean categories.

4 months later, as I'm writing this and picking the bits of eggshells from my eyebrows:

- 1,591 (task class, model) cells to learn over => classification by the judge was broken, initial closed enum idea could have worked but I liked my SPC based theory more
- zero arms ever crossed the threshold where the bandit is allowed to trust its own estimate. The best reached 17 observations against the 20 required. Garbage in, garbage out.

To sum it up: every routing decision was epsilon-greedy anyways because I hoped that eventually every model would agree on a common taxonomy when working on the same small set of tasks/codebases.
First egg.
