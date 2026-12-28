+++
title = "Redundancy Requires Separation"
date = 2026-12-28
description = "A second copy does not create resilience when the same failure can destroy both copies at once."
[taxonomies]
tags = ["software", "resilience", "architecture", "security", "tolkien"]
[extra]
cover = "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200&q=80&auto=format&fit=crop"
+++

A second copy is not necessarily a second chance.

Two database replicas in the same machine can disappear with one disk. A backup beside the data it protects can vanish in the same fire. Services deployed to different servers can still share one network, one credential, or one mistaken command. The inventory says there are several copies. The failure sees only one boundary.

Resilience therefore depends less on counting components than on separating their ways of failing. A useful backup should outlive the original storage, the host, and ideally the place that contains them. A replica should not share every dependency with its primary. Recovery credentials should not be trapped inside the system they are meant to recover. Independence is the property that makes redundancy real.

The Rings of Power looked distributed. Their bearers were many, their purposes differed, and the Three were made without Sauron's touch. Yet the One Ring bound the rest to a single hidden point of control. Their plurality concealed a shared failure domain. When the One was destroyed, the power of the others faded with it. Tolkien's architecture was not merely centralized. It was designed so that apparent independence ended where it mattered most.

Software often repeats this mistake without malice. We add instances, copies, and fallback paths, then leave them under the same authority and call the result safe. The remedy is not infinite duplication. It is to name the failure being covered and place at least one recovery path beyond its reach.

Ask a harder question than “How many copies exist?” Ask what single event can still take them all.
