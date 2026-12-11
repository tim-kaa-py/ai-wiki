---
title: "Harness Data Flywheel"
type: "concept"
description: "Jediah Katz's cycle in which a harness makes a task class feasible, usage data teaches the model the skill, the harness deletes its scaffolding and moves to the next frontier; plus the shim, primitive and Hyrum's-law practices that keep scaffolding cheap to delete"
pillar: "understanding"
tags: [harness-engineering, agents, training, architecture, strategy, best-practices]
sources:
  - "summaries/2026-10-19_ai-engineer_is-the-agent-harness-dead.md"
timestamp: "2026-12-11"
---

# Harness Data Flywheel

Jediah Katz (longtime engineer on Cursor's agent harness, speaking at AI Engineer, October 2026) names the cycle by which an agent harness makes its own scaffolding obsolete, and uses it to answer "is the harness dead?" with no. The flywheel explains both why critics see harnesses shrinking and why harness work does not go away. *(Source: Jediah Katz, AI Engineer 2026-10-19)*

## The Cycle

Katz's five steps [06:20-06:56]:

1. The harness brings harder tasks within reach.
2. More users productively attempt those tasks with agents.
3. More usage data reaches the labs.
4. Models learn the skills natively.
5. The harness deletes the scaffolding it needed for those tasks.

The loop closes at [09:59-10:22]: once a capability (coding, in his telling) is commoditized by the model, the harness moves to a new frontier where the model is still weak, and the cycle restarts. He calls this "the core idea" of the talk [10:42]. The recap frames "the harness got dumber at coding" as the flywheel at work [17:38-17:46]: the harness is always obsolete for yesterday's tasks and necessary for tomorrow's.

**Evidence level.** The talk shows the mechanism as a diagram only. There is no data on how fast a skill transfers from harness to weights, and the "data shared with the labs" step is asserted, not shown. Katz also predicts the flywheel is speeding up, with product moving faster than models again, so harnesses "get messier before they get cleaner" [14:24-14:41].

## Where It Sits Among Neighbouring Ideas

- **[Craft of Subtraction](harness-engineering.md#craft-of-subtraction)** says every harness component encodes an expiring assumption, and the harness space "moves" rather than shrinks. The flywheel supplies a causal story for *why* the assumptions expire (usage data trains the skill in) and *where* the space moves to (the next task class the model has not mastered).
- **[Product Overhang](product-overhang.md)** is the inverse case: the model already can, and the product fails to let it. The flywheel's frontier step is the case where the model cannot yet, and the harness carries it until it can. Once the model absorbs the skill, the leftover scaffolding becomes hobbling unless it is deleted.
- **The new-frontier evidence is in-house.** Katz's example is his own product, an autonomous-colleague assistant spelled "GrokBot" as heard in the talk (unverified spelling), where the team is *adding* prompts and guardrails back for tasks models have not nailed: website flows such as slide decks and travel booking, status communication, acting versus asking before risky actions, and learning the user through memory [08:32-09:29]. By the flywheel's own logic, those additions are temporary scaffolding too.

## Practices for a Harness That Expects to Be Deleted

Katz's design goal is that features are cheap to ship *and* to unship [14:41-14:48]. Three means:

### Track shims centrally and let a bot retire them

A **shim** is a deterministic guardrail that patches model misbehaviour, such as nudging the agent that "the user's waiting on you" when it responds too slowly [16:14-16:25]. Katz calls them "kind of like hacks" that the team would rather ship now than wait for the next model checkpoint. Cursor registers every shim centrally and logs each firing; a bot watches the dashboard and opens a PR to remove any shim that stops firing [16:35-16:52].

**How to apply:** tag every workaround prompt line, hook or guardrail in your own setup as a shim, log when it fires, and after each model upgrade review the ones that stopped firing. This is a cheaper, continuous complement to [Cherny's periodic ablation](harness-engineering.md#ablation-the-named-procedure-cherny-july-2026): ablation finds lines that never earned their place, firing logs find lines that stopped earning it.

### Build on primitives, not per-feature integrations

A **primitive** is a building-block interface that composes into features, so a feature can be added without complicating the agent and removed without a refactor [15:23-15:39]. His example is **subscriptions**: one framework and one tool through which an agent wakes on events (a Slack post, CI going red on a PR, a time of day), instead of a separate integration per event source [15:44-16:08].

### Expose fewer internals (Hyrum's law)

Whatever a harness exposes to users, some user comes to depend on, so every exposed internal becomes a feature that cannot be unshipped [14:53-15:15]. Katz's rule is to hide internals so they stay deletable.

## What the Flywheel Does Not Delete

Katz's second argument against "the harness is dead" is that some harness parts are not skills a model can learn: the cloud runtime for multi-day tasks, trust and security (scoped permissions, guardrails against catastrophic actions), and efficiency (cache hit rate, token efficiency, model mix) [12:07-14:13]. Those stay in the harness whatever the flywheel absorbs. See [Harness Engineering § What Models Absorb and What They Cannot](harness-engineering.md#what-models-absorb-and-what-they-cannot-katz).

## Related Pages

- [Harness Engineering](harness-engineering.md) — the discipline; craft of subtraction and ablation
- [Product Overhang and Hobbling](product-overhang.md) — the inverse case: capability present, product absent
- [Software Factory](software-factory.md) — Katz's "meta harness" example of a factory loop
- [Meta Harness](meta-harness.md) — the Stanford optimizer, a different use of the same word
