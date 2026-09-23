+++
title = "Swiss cheese model: a systemic approach to AI shenanigans"
date = 2026-09-09
description = "risk remediation and post-mortem with agents"
+++

Last time I wrote about prompts, their care and feeding. Today I'll talk about their associated hazards and how to turn resume-generating events into harmless quirky episodes of stochastic mischief.

In the intro I talked about aviation. I like planes, I love the swiss-cheese incident model and I am fully sworn to spreading the Just culture everywhere I go.

Both humans and LLMs encounter lined-up-holes situations that create incidents. You can't fire an LLM, or sue them (yet) so the implicit threat that passes for a security policy in so many workplaces doesn't work on them. Even if it did they'd have forgotten about it by the third compaction anyways.

So, how do we keep prod tables from getting dropped because the migration was too frustrating to write? How do we debug and validate code that gets written ten times faster than we can read it?

Given we already have a reproducible playground that can be easily reset (you can even let the agent reset it itself when it gets stuck!), the question becomes how to know when something needs resetting in the first place.


So, let's take the worst case. Shipping went smoothly:

- CI/CD passed without a hitch
- the PR looked alright
- preprod rollout was good
- blue-green deployment didn't summon customers with torches and pitchforks to HQ nor social network rumors that some of them were getting shortchanged
- your statistics-based alerts remained silent and otherwise everything was good

Then tragedy hits. Some malformed data is showing up somewhere. That's worse than a service simply being down, especially if you work in a regulated vertical.

Thankfully, the rollback of the execution layer is easy (because prod is cryptographically pinned), purging the data was done quickly while respecting your RTO and the dragons went back to sleep on your SLAs.

Every gate was in place, proven as working and you still got an incident. This is why I believe in the Just Culture principle and having a systemic approach: it's not about "who broke prod" but rather "how could the system have prevented it".

Next post: the bughunting protocol, and why the layers have to be decorrelated to work at all.

#agenticAI #safetyculture #incidentresponse #cybersecurity #devsecops
