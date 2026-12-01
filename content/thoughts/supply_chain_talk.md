+++
title = "Supply chain attack demo"
date = 2026-11-23
description = "new deployment ethos for demos and classes"
+++

Last week it was my privilege to present a supply-chain attack demo at the Catamania expert's day.
It was my first time in such a setting and with such prestigious guests! It was also my first time with a new setup.

Context first: I'm all about reliability, reproducibility and cryptographic attestation. It's not just holdovers from my days at my alma mater (cryptography lab of Université de Limoges, part of the XLIM network), it's also a passion.

This naturally led me to nix, and studying attestation throughout the supply chain (which is why Cyrille SALMON invited me!) at the time I had one approach for critical stacks: specify a complete appliance, from the kernel modules all the way to the userland stack, make it a fully verified ISO with an SBOM and roll with it.

This naturally builds on my habit to doodle systems behavior using a TLA+ formal spec first, I can identify which functional components I need and spec out the behavior before going shopping for implementations.
It can also be heavy and unwieldy.

Enter Steven LE BRIS, DevSecOps extraordinaire (the Engineer behind the recent CyberZerk CTF!) but Pragmatist first and foremost (that's a lot of caps but if you know the man you'll understanded the need for emphasis).

Steven and I regularly disagree on two things: how far formal methods should go in everyday engineering, and whether Nix justifies its complexity when Terraform and Kubernetes already cover so much ground.

So I gave it a try, go up one abstraction level for a project that had high enough stakes that I would really give it my best: prepare the expert's day without using nix at all:
- opentofu
- kubernetes
- usual CI/CD tooling for java
- Scaleway's awesome Kapsule offering!

No more bottom-up full-system building, in-depth description of each class of cattle. I still run my personal fleet of nix machines but now I see how I can expand it, give it scalability and make overall management easier by choosing a higher level of abstraction based on my actual SLOs.

I was blown away.  Not only do I still have a fully declarative system where I can track changes at the commit level but it's simpler to work with finops-wise. I can now deploy labs more reliably without as much overengineering. Basically no more sel4 just to get a GPIO go blinky. I still have the git repo and the bucket with the tf state so if I need to do this demo again it's one command away, and in the meantime it costs almost nothing (did I say Scaleway's Kapsule is awesome? free control plane and nodes with SLAs for all needs!).

So big thanks to Cyrille for this opportunity and Steven for tempering my passion for functional purity with much needed battle-tested, hands-on advice. Bigger thanks to my Significant Other for putting up with my ranting about the awesomeness of terraform and kubernetes and not leaving me tied to a rock during our holiday abroad.
Cheers,

Now back to our regular programming of overengineering and misapplied computer science
