+++
title = "task management over model classes for cost savings"
date = 2026-09-22
description = "using different models for different tasks is good, how do we make it reliable (part 1)"
+++

"The import of an act lies not in what that act resembles on the surface, Mr. Potter, but in the states of mind which make that act more or less probable."
(Harry Potter and the Methods of Rationality)

Time to wrap up this series. We talked about a lot of things around AI and vibe-coding. One aspect I didn't cover is that those things are COSTLY! When running any AI system in prod (that you do not self-host), you want to watch your token usage. You can find articles about how billion-dollars ARR companies blew their whole 2026 token budget in a quarter. If you're a freelancer, you know that going over your 5 hours or weekly limits can mean spending as much as you spend on your monthly subscriptions in a matter of minutes (and that's without running a gastown instance!).

Early in the series I talked about context management. It helps with token efficiency as well. A less bloated context means you don't spend tokens surfacing skills and informations that aren't useful for the task at hand.

Main issue I have is that it's a static gun shooting at a moving target: you don't have much time for bracketing and the target won't stop for you.

Let's study this systematically, why is the target moving?

- because humans consume tokens => you are not just outputting the same prompts all day every day
- because software engineering is still 95% thinking and 5% writing/implementation. You can't outsource that to an agent
- because business requirements evolve (used to be 5 years and a research team to tell a picture of a bird from a trashcan)

Running unconstrained agents on production to crank out money-making features is like playing high-stakes russian roulette: sooner or later the variance will get you.

I don't know about you but I'd rather be counting cards in the back with the bankroll to weather the swings. Time to burn the tables and avoid going bankrupt in the process!

My tools:
- opentelemetry spans => correlated with prompt logs they tell you what your agent is doing and why
- SPC (statistical process control) => monitor your token usage against an evolving taxonomy of activities (you might not be industrial-like in your output but you are likely a creature of habits with consistent behaviours over specific task classes)
- Multi Armed bandit approach with a Q table for learning (going from the table games to the slots) and epsilon greedy approach so we don't stay latched to one model while others appear and are actually better but we haven't tested them- One low-cost coding agent subscription (2.5% of my frontier model usage subscription price, gives wide access to open source models)

Part 1 of 4.

#agenticAI #FinOps #riskmanagement #bandit

