---
title: "Is the Agent Harness Dead? — Jediah Katz, SpaceXAI"
type: "youtube"
channel: "AI Engineer"
date: "2026-10-19"
resource: "https://www.youtube.com/watch?v=7Y4sbZgBdnc"
pillar: "building"
tags: [agents, architecture, training, evaluation, strategy]
timestamp: "2026-12-11"
extraction_method: "whisper-local"
video_id: "7Y4sbZgBdnc"
duration: "18:14"
---

[00:00] Jediah Katz: My name is Jediah, and I joined Cursr early in 2025 as the longest tenured engineer working on our agent harness.
[00:23] And recently, I came along to SpaceX as part of the acquisition of Cursr.
[00:29] So, today I want to talk to you all about how the agent harness has evolved to where we are today, and where I think things are going.
[00:39] And, there's a motivating question that I have for us to answer today, which is: Is the agent harness dead?
[00:49] So, let's get started.
[00:53] Here's a more natural and flowing version of that script, which reads like a cohesive conference
[00:59] talk rather than a series of short points.
[01:02] Oops!
[01:03] Just making sure everyone's still got their slop detectors on before lunch.
[01:07] No, for real.
[01:09] So, the story starts in early 2023 when "Prompt Engineer" was the hottest title out there.
[01:17] By mid-2025, that had evolved to context engineer, someone who programmatically puts the best context for the model together on the fly.
[01:27] And then, only at the beginning of this year did the industry land on the term "agent harness" and "harness engineering" to describe work that my team and I have been doing for a while.
[01:38] So, what's in an agent harness?
[01:43] The harness is like the eyes and the hands for the model.
[01:48] It wraps around the model, steers it, and connects it to the world.
[01:53] Users connect to our harness through apps, and then the harness connects the model to computers and also to third-party services like MCPs.
[02:02] I like to divide the harness into two layers: the runtime and the context and orchestration layers.
[02:10] It controls where the core agent loop runs, and how state is stored so that work can resume.
[02:20] Building this foundation is a lot like traditional software engineering.
[02:26] And then, the context and orchestration layers are kind of like the Wild West.
[02:31] This is what a lot of people refer to when they talk about the harness.
[02:36] These parts of the harness control which models are called when and what context they see.
[02:44] That includes things like prompts and tools, of course, but also memory, compaction, and a bunch of tricks you might not know that we do to make the agent behave in the way that we want.
[02:55] So, this is the area that I primarily work in.
[02:59] In the new year, we kind of hit peak harness.
[03:03] Cursor announced that we had created a browser entirely from scratch using a new long-running harness called Grindswarm.
[03:12] This was a multi-model harness that orchestrated a lot of agents and a lot of machines, and it was very expensive to run.
[03:22] It actually took down Cursor maybe once or twice to get this demo.
[03:26] Now, like anything in the world of agents, it only took a few months of peak harness for people online to start saying that the harness was dead.
[03:39] Tariq from Anthropic talked about how they had killed much of the system prompt from cloud code.
[03:45] Gary Tan from YC thought that the harness would fade away and only skills would matter.
[03:53] Even myself and my colleague, Stefan, we wrote about how we had removed all these guardrails that we had in Cursor to patch over gaps in the model's intelligence.
[04:03] We used to have things like a small model just to apply code edits to a file because the frontier models weren't good at this.
[04:11] We also had all sorts of coding-specific instructions like how to explore the code base and how to check your work.
[04:17] So, if all these people were saying the harness is dead, they were saying that smarter models are what killed it.
[04:27] And there's a lot of evidence for that.
[04:31] I want you all to think about a very simple harness where the model only has access to the shell and to all of my secrets.
[04:39] Please don't screenshot this slide, by the way.
[04:40] This one's off limits.
[04:43] So, who here thinks that this really simple harness would do just as well on coding evals as a more sophisticated one?
[04:52] Maybe some hands, who thinks it would, who thinks it would if you, raise your hand if you think it would.
[04:58] A few hands, but most of you know.
[05:00] So, a few recent studies tried to investigate exactly that question.
[05:05] The first one, out of UC Berkeley, tried seven different frontier models on a series of harnesses including Pi, Codex, and Cloud Code.
[05:14] And what they found, particularly on the newer, smarter models, is that the choice of harnesses did not actually make a difference significantly in the score on SweetBench Lite.
[05:26] And then another study from Apple and EPFL found similarly that a dedicated MLE harness did not make a big difference on an MLE bench.
[05:36] So, what is going on here?
[05:38] Is it actually true that the harness is dead? Are they right?
[05:42] Here's what I think that the evidence shows.
[05:45] A fancy harness in this day and age no longer adds coding intelligence.
[05:49] I think that is true.
[05:51] I know that's surprising.
[05:54] But these things that we used to do in the harness to patch over gaps in the raw coding muscle memory of the model,
[06:00] like teaching it how to explore the code base, how to work persistently for a very long time with things like slash goal,
[06:08] how to run tests to check your work, the model has natively absorbed these skills.
[06:16] So, why is this happening?
[06:20] It turns out the harness is actually making itself obsolete through what I call the data flywheel.
[06:27] So, in this process, the harness brings harder and harder coding tasks within reach.
[06:34] At that point, more users can productively attempt those tasks with agents.
[06:38] That means more coding data is shared with the labs.
[06:41] And eventually, the models learn natively how to do these skills well.
[06:47] Eventually, the models get so good that the harness can actually delete the things it needed to do to make those tasks work in the first place.
[06:56] It's a very interesting process.
[07:00] So, that's how you get people saying that the harness is dead.
[07:04] And if the models are good enough to code well in any harness, then why should you care?
[07:08] Does it really matter which harness you use?
[07:12] Is the harness really dead?
[07:14] I say no, and there's two reasons why.
[07:18] First of all, and I'm going to go into both these points,
[07:20] the harness actually opens the new frontier of tasks for the model to solve.
[07:26] And then, second, there are some tasks or some parts of the harness, especially outside the context layer,
[07:31] which the model cannot absorb.
[07:34] So, to first talk about how the harness unlocks the next frontier, I want to talk about GrokBot.
[07:40] Who here has tried GrokBot?
[07:42] Can I see some hands?
[07:44] Awesome.
[07:44] Let's go.
[07:45] That's great.
[07:47] So, for those of you who haven't, GrokBot is our autonomous colleague who gets work done for you.
[07:52] Not just coding, but all kinds of knowledge work.
[07:56] And I really recommend you try it.
[07:58] I'm not going to sell too much, but it's a groundbreaking new product.
[08:00] It's already created a new category.
[08:02] Let's just talk about the harness, though.
[08:05] So, GrokBot has a new kind of harness that operates not based off of one-off chats,
[08:11] but long-lived coordinator bots that orchestrate a fleet of worker agents.
[08:16] You can kind of think of it like hiring a high-powered lawyer who deals with you directly and owns
[08:23] strategy, but they farm out their tasks to a team of paralegals. It's like that.
[08:32] Now, something interesting about the GrokBot harness is I mentioned how in Cursor we have
[08:37] found ourselves removing things from the harness, removing prompting, removing guardrails as the
[08:42] models got smarter. But, curiously, in GrokBot, we've actually found ourselves putting back a lot
[08:47] of these things, adding new prompting, adding new guardrails. And that's because there's a lot of new
[08:53] tasks in this new way of working, in the new domains that GrokBot is meant to solve, that the
[08:58] models have not nailed yet. To give a few examples of those kind of things, just a few things that we're
[09:04] focused on right now when it comes to GrokBot. There's key website flows like making slide decks
[09:10] and booking travel, communication. An autonomous colleague needs to keep you up to date on what it's
[09:14] been doing without overwhelming you. Acting versus asking is another big one. GrokBot can do a lot of
[09:20] things which are kind of risky in some sense, like emailing your colleagues. You want to be able to do that,
[09:25] but you only wanted to do it in the way that you intended. And then, of course, learning over time
[09:29] the way that you work through memories is another big focus.
[09:36] So, those of you who might have pushed the boundaries with coding agents might have noticed
[09:41] that none of these tasks are new. But for GrokBot, they're much more important because everybody is
[09:47] needing them in some way. And right now in GrokBot, it is the harness that is making these tasks feasible.
[09:53] Of course, the model is a big part of that, but the harness is helping bring them in within reach.
[09:59] So, going back to our data flywheel, GrokBot, that example, lets us fill in the last arrow in our
[10:06] cycle, which is when a capability like coding gets commoditized by the model, it's actually the harness
[10:14] which unlocks a new frontier for the model to then solve and kicks off that flywheel again.
[10:22] So, that might look like taking on new tasks outside of the coding domain,
[10:30] as we just saw with GrokBot, or it could just mean taking on tasks in the software engineering job
[10:34] beyond pure coding. I'm sure some of you here are pretty senior in your software careers, and you might
[10:39] know the more senior you get, the less coding you're actually doing. So, there's a lot of other things
[10:42] in the job that matter. This is the core idea that I would like you to understand, this flywheel and
[10:48] how the model and the harness together drive it. One more example of how the harness can unlock new
[10:57] frontiers is some of you may have heard of this idea of the software factory, where you have multiple
[11:03] agents coordinating together to solve the full software development life cycle. Now, this is far from a
[11:10] solved vision, but there's a lot of innovation happening across the industry at the harness. To give an
[11:19] example of how this might manifest internally, we have a lot of channels where someone might report a bug
[11:24] to that channel, and then an automation immediately auto triages that bug. Then it might kick off a cloud
[11:29] agent to try to fix the bug, and that agent will use our tooling to show before and after videos to prove
[11:35] that it's fixed. And then, once that fix is deployed or is merged and starts deploying, we have our rollouts
[11:41] product, which kicks off another agent to watch in production for any issues.
[11:50] So, you can think of all this as almost like a meta harness, which is orchestrating many agents
[11:56] together. That's how I would like you to think about this. So, that's the first reason that you should
[12:01] care about the harness, because a frontier harness is needed to be at the frontier of agentic tasks.
[12:07] And then, the next reason is there are some parts of the harness that the model can't absorb. So,
[12:12] let's talk about those.
[12:16] First of all, there is the infrastructure and runtime needed to make an autonomous colleague reliable.
[12:21] Over the past year plus, we've gone from agents that work on a typical task for minutes, to hours, to days,
[12:28] and even longer. And there's just no way that this can work on one person's laptop, which might go to sleep.
[12:36] It has to be running in the cloud if you really want an autonomous colleague.
[12:43] And then next, we have trust and security. Yes, like we saw before, a simple harness with just bash and all
[12:49] your, you know, all your API keys in a file can solve coding tasks, but you probably don't want to
[12:54] give all your API keys in a file to the model. Or, if you're okay with that, I'm sure that your head of
[13:00] security would have something to say. So, this is obviously really important. Companies where we want to
[13:06] have permissions that are scoped down to specific agents and specific people, but it's also important to have
[13:11] guardrails for anyone who doesn't want to wake up one morning to a really catastrophic action or to a
[13:16] $10,000 API key, right? And then finally, there's efficiency. If you think back to those two studies
[13:25] I showed where the choice of harness did not make a significant difference in eval scores, both of those
[13:32] studies actually found that there was a significant difference in cost per task. I have personally been
[13:38] focused over the past month on optimizing the efficiency of the GrokBot harness.
[13:43] Now, through tweaking variables like cache hit rate, improving that, token efficiency,
[13:50] model mix, we were able to bring down the costs and the speed of GrokBot significantly for users
[13:56] without any hit to quality. Users have really, really been appreciating this. It's been awesome to see.
[14:01] So, now, it could be an entire different talk about how we did this, but the key takeaway here is that
[14:08] the more and more that you use agents to do your work, the more it matters, the more valuable it will be
[14:13] for you to have the most efficient harness.
[14:18] So, by now, you might be convinced that the harness still matters. Then you might be asking, what's next?
[14:24] Here's a few trends that I'm anticipating. First of all, that flywheel is speeding up. And right now,
[14:31] we've entered a new age where the product is once again moving faster than the model. That means that
[14:35] the harness is going to get more messy before it gets cleaned up. There's going to be more things shipped.
[14:41] So, because of this, we're expecting people to build their harnesses, design them so it's easier to
[14:48] ship and unship new features. One way we're already seeing that manifest is with both GrokBot and other
[14:53] similar products, less and less of the harness inner workings are being exposed to the user. Some of you
[14:58] may have heard of Hiram's law, which says that anything that you expose to users, they will come to depend on.
[15:05] Now, obviously, there are trade-offs to giving users less, you know, less visibility into what's
[15:10] happening. But one advantage is that there's less change management to deal with and you can iterate
[15:15] much faster. Now, another way that we've been seeing this trend manifest is a bigger focus on
[15:23] designing primitives for agents. Primitives are like building block interfaces that can be composed and
[15:30] extended into powerful features. When you have primitives, you can add new features,
[15:35] features without making things more complicated for the agent, and you can remove features without
[15:39] having to do a complicated refactor in your code base. It's just good engineering. One example
[15:44] across our agent harnesses of a primitive we've added is called subscriptions. Agents need a way to wake up
[15:50] in response to events. Those might be someone posting in Slack, CI going red on a PR that the agent cares
[15:56] about, or just a certain time of day. Now, rather than having one separate integration or, you know,
[16:03] having separate integrations for each of these things, we have one framework and one tool that the model
[16:08] can use or the agent can use to subscribe to an event. And then another cool thing that we do,
[16:14] I mentioned earlier that we have these deterministic guardrails to patch over bad behaviors in the model.
[16:19] That might be, for example, if Grokbot doesn't respond to the user fast enough, and we might give it a
[16:25] little nudge and say, hey, the user's waiting on you. Now, we'd rather not do these things. They're kind
[16:31] of like hacks, but we would rather fix them now than, you know, wait for the next model checkpoint to get
[16:35] released. So in order to make our code base, you know, be less messy and have less of a worse time
[16:42] iterating the future, we track all these things, which we call shims centrally, and every time the model uses one,
[16:47] it gets logged. So now we have a bot who watches this dashboard, and whenever a shim stops firing,
[16:52] that model or that agent will put up a PR and say, this shim can be cleaned up.
[16:58] Another thing that I think is next for the harness is it is moving up to a higher level of abstraction.
[17:04] Yesterday's generation of harnesses were built from composing a bunch of LLM calls. Now the new
[17:09] harnesses we're seeing, like Grokbot and the software factory, are using agents as the core building block.
[17:15] And then finally, I predict that within six months, 90% of agent work is going to run off the laptop.
[17:22] This is already where things are going, and I think there's just no way that, you know, this is not
[17:27] necessary in order to have truly autonomous agents who can, you know, really work with us in the way
[17:33] that we want. So is the harness dead? The parts that made it smarter at coding? Yes, that is the flywheel at work.
[17:46] That is the flywheel at work. But the harness, as we saw, is how the agents can unlock the next frontier of work.
[17:53] And then also the trust, the efficiency, the infrastructure that the harness brings, those things are not going anywhere.
[18:00] So yesterday's harness may be dead, but long live the agent harness of tomorrow. Thank you.
