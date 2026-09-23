+++
title = "Swiss cheese model: skills applied"
date = 2026-09-16
description = "bug reproducibility at spec and code level"
+++



Last post ended on a bad day: malformed data in prod, rollback done, dust settled and everyone not shellshocked in the devsecops team already wondering what happened.

Debug time!

A while back I described a protocol worth implementing both as an agentic skill and a personal workflow for bughunting.

    look at the spec
    find out the violated invariants/temporal properties and add them
    make the bug reproducible
    git bisect until you find the culprit

Why make it a skill? Because when we do that we are handing our agent the description of our quarry: find the implementation that violates this specification, track down the behaviour that violates those invariants/temporal properties.

And we can cry "havoc" and let them slip their leashes, because they are confined to a safe playground they can blow up and reset as they go.

Meanwhile we do our own bughunting and let humans keep the write privileges to production.

Once we have found the commit that introduced the bug we also have the complete chain: which task was it part of, what prompt was used, which gates were passed and what version of the LLM was in play (if self-hosted). Those are the coordinates to our holes in the swiss cheese and having identified them we can now proceed with filling them.

Those layers can't all be the same model looking at its own work: if they depend on the same system they share failure modes and can't act effectively to provide us with defense in depth. That's why you need different models and humans in the loop. Plural. I might get blindsided by something that was obvious to one of my coworkers.

Next time we'll discuss how we can do that without blowing up all our profits in tokens. Safety, auditability are great but businesses live and die by profitability and cost-management.

#agenticAI #safetyculture #incidentresponse #cybersecurity #devsecops

