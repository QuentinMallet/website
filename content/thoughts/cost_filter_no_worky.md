+++
title = "Broken prompt routing"
date = 2026-11-05
description = "egg meet face"
+++

Last post on this series and second egg on my face while building a prompt routing system that would leverage open weight models intelligently over time, learning from my habits and save me tokens!

My cost filter => overrule my bandit decision if I am running out of frontier model tokens or if I decide to overrule it because I know that qwen can do the job without having to bother claude.

Well, it turns out that instead of being a rare occasion it happened 74% of the time, and when it did the bandit wouldn't get updated. I learnt how to better leverage a wide model catalogue but my tool learnt squat.

Once the dust settled I ended up with a simpler, more reliable system:
- Agent A spawns a delegation by giving a rough estimate of the complexity (closed enum), collects a result and gives a usefulness score
- behind the scenes: simple epsilon-greedy algorithm based on an exponential moving average over the scores and a budget heuristic to use open-weight models first
- peer-authenticated enrollment over Unix sockets (SO_PEERCRED), with messaging over the local MCP server: a unified mailbox that lets my agents talk to each other
- a way to quickly and automatically compare low-cost open models against each other. Turns out a whole lot of my development work is perfectly well served by open-weight models rather than frontier ones

This was NOT a profitable endeavor (who knows, if I keep using it without working w/ it for the next 50 years it might reach break-even!), but I did have fun and that's what side-projects are for.
