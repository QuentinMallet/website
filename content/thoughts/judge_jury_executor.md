+++
title = "Judge, jury, executor"
date = 2026-10-19
description = "proto ai software factory"
+++

Token-budget management is a complex problem. Many moving parts, different projects, different usecases. First lets do a kobayashi maru: simplify the constraints.

I initially started with wanting a smart router that could monitor my budget usage and route towards different models based on that as the week went on. Thats easy: take the percentage use, extrapolate and youre good to go.

First problem I encountered was the inherent limitations of linear extrapolation: I am not linear. Over the week, productivity follows an early burst (lots of testing, prototyping) then decays as I narrow my focus and spend more time thinking in depth. I also have engagements, I am not cranking out code while doing audits. So now it means I need a system that can learn over time, see the patterns and update its estimates based on historical data so outliers dont throw it into pathological behaviors. And thats in a moving environment: new models become available, pricing evolve and so on. When I put tokens in the machine and pull on one arm I might get something great or something crummy out and theres a technician behind the scene that keeps changing the machines inner workings. Id better choose the right arm to pull and be able to change if it stops being good. I also need to check other arms from time to time to see if they get better than mine own! How do you measure output quality? Well, I had a great theory when I initially wrote this post (May 2026), by the time I published it, reality had repeatedly shown me that while elegant it wasnt all that useful.

The plan was to feed the existing pre-merge gates straight into the Q table: architect review (does the implementation match the formal spec? do the tests match the spec invariants and properties?) and code quality review.

Initial design had a judge (some fixed, stable, low cost model) to review session traces.

Of course I had many instances of fun inference related accidents
- a judge recursively judging its rulings and blowing up my token budget in short order
- session trace size getting too big and seemingly good decisions for the judges context window management turning out to be disastrously wrong (good delegations being tagged as completely useless because of heavy-handed redaction) 
- recursive traces (span with spans within them, tool calls and so on) being misrouted: this tool call worked! that was useful! useful session is useful!

It took quite a lot of thinking and wasted tokens before I decided to completely drop that judge idea and instead tell the end-user to kindly label the result. At that point: - a local elixir http mcp listening on localhost and tools to delegate tasks to subagents based on reasoning level requirements - a Rube Goldberg monstrosity that sounded way better in my head than it executed on actual silicon. Next time: details on the latter
