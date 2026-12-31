---
layout: post
title: "Build first, align later: what changes when a prototype costs a week"
date: 2026-12-30 00:00:00 +0000
categories: [ai-agents, engineering, organization]
---

Anyone who has worked in a big organization for long enough knows this story.
You spot a problem, you build a solution, and after six months of hard work
you launch it. A few months later you find out that another team has been
building almost the same thing. You get on a call, you talk about converging,
and sometimes the outcome is that their solution replaces yours.

That hurts. Sometimes it is the right outcome: their solution is more mature
and better supported, and you are lucky to have it. Other times the
replacement comes from a corporate direction to converge. The other team has
the mandate, you retire your own solution, and you live with one that doesn't
fully address your needs. Then you file enhancement tickets and wait another
three to twelve months for them to land.

After a year of building with AI agents, I think that story is ending, and
the habits we built around it need to change too.

## The old playbook, and why it was right

The lesson most of us took from those experiences was simple: before you
build anything, ask around. Explore what already exists inside the
organization. If a vendor offers most of what you need, consider the vendor
first. Only build when you are sure nobody else has it.

That was the right call, for two reasons.

1. **Building was expensive.** A first production release usually took many
   man-months. Three people for three months is nine man-months, and that is
   a modest project.
2. **Losing was expensive.** If your solution was later killed in a
   convergence, all of that effort was gone, and you were the one who had to
   live with the replacement.

When a mistake costs nine man-months, a few weeks of alignment up front is
cheap insurance.

## What a year with agents changed

The cost of building has changed so much that the old trade-off has flipped.

- **A prototype takes one person a day or two.** Getting it production
  worthy takes another week or two, not three to six months.
- **Finding a twin late is no longer a disaster.** If another team turns out
  to have something similar, I can ask an agent to compare the two code
  bases, then ask the other team to support the part my team needs.
- **Merging is cheap too.** The other team can bring my feature into their
  solution with an agent in days, not in another three to six months.
- **Nobody is emotionally invested in the code.** When every one of 100k
  lines was written by hand, scrapping it was painful. Now the developer
  spends maybe 10% of those two weeks on design and prompts, and the agent
  writes the tens of thousands of lines. The worst case is throwing away a
  couple of part-time weeks.
- **The builder learns a lot.** Whoever builds the prototype learns the
  problem in depth, and learns how to work with agents along the way. That
  is valuable even if the code gets thrown away.
- **You only find the hard part after version one.** Anyone can create an
  agentic solution in a few minutes or hours. Making it good, and scalable
  for engineers who don't have a programming background, is still
  difficult, and you usually discover how difficult only after the first
  version exists.

So my view now is the opposite of the old playbook. Every team should feel
free to prototype its own idea, even before asking around. The stakes are
low, and the learning is real.

## Software is the means, not the end

There is a quieter change underneath all of this, and I think it matters
more than the speed.

When we spent months writing tens of thousands of lines by hand, we became
attached to what we built. That was only human. The software carried our
nights and weekends, so when someone proposed replacing it, the question we
asked was "how do I keep my solution alive?" Convergence felt like a loss,
and defending the code could easily become the goal.

Now that building is cheap, that attachment has very little to hold on to.
That frees us to ask the question that should have come first all along:
am I solving the problem for the company?

Software was always a means to an end, never the end itself. The end is the
engineer who closes a design faster, the flow that stops failing, the
question that gets answered without a ticket. If another team's solution
gets there better, the right move is to adopt it and bring over the one
feature my team still needs. If mine gets there better, theirs should merge
into mine. Either way, nobody has to lose. What matters is that the problem
gets solved, not whose code solved it.

## The part that is still hard

Vibe coding only gets you so far. A prototype without a proper architecture
works until the third feature, and then every change breaks something.

What works for me is to give every solution an `architecture.md`, and to
record how it evolves in Architecture Decision Records (ADRs). Every feature
change is reflected there. That way both I and my agent know how the
solution is designed and why it ended up that way. When another team wants
to compare or merge, those two documents are what make the comparison fast.

Anyone can do this. Laying down a solid architecture, though, still takes
some experience, taste and judgement. As models get better, they will need
less of this input. A model given a solution plan may soon create the
`architecture.md` by itself and keep it current as best practice. Until
then, experienced developers have a gap to bridge. Their job is to help
others raise productivity, code quality and access to knowledge, while
keeping good engineering practice around AI: human oversight, technical
rigor and accountability.

## Two dashboards, one engine

Here is a pattern I see often. Several design teams each build a dashboard
for their flow runs. That is a very common need, so it looks like obvious
duplication.

But each team has its own specialty. One team runs the same flow on the same
design with different vendor tools and different parameters, because it is
benchmarking. Another team cares most about bringing design violations down
quickly, so its dashboard is built around self-debugging. Same base, very
different features on top.

The old answer was to stop both efforts and sit down for "alignment", which
takes a couple of months. I'd rather neither team stops. Let both build, and
keep convergence as an opportunistic goal. When the two meet, the converged
result might be one dashboard engine with two specialties, benchmarking and
self-debug, that each user can switch on or off. Both teams get there
knowing their own deepest problem much better than any alignment meeting
would have told them.

## What didn't get cheaper

To be fair to the old playbook, not everything got cheaper.

- **Support.** Someone still has to answer users' questions and fix things
  when they break, and that does not get cheaper with every prototype.
- **Documentation and onboarding.** Users need to know which tool to use and
  how to use it.
- **Users' attention.** Ten dashboards that each cost a week are still ten
  dashboards that someone has to choose between.

So prototypes are cheap, but production solutions that people depend on
still carry a long tail. That is exactly why teams need to find each other.
They just don't need to do it before they start.

## Build first, then make it visible

For most of my career, "ask around before you build" was the wise move,
because building was expensive and losing hurt. That instinct was right for
its time. It just hasn't caught up with what changed.

So I would flip it: build first, then make it visible. Share what you made,
which problem it solves for your team, and the `architecture.md` that
explains how it is put together. Convergence happens when two prototypes
meet, and they meet much faster in the open than in a three-month alignment
meeting. The cost of reverting a decision has never been this low.

Visibility still matters. It just shouldn't be the gate that decides whether
you start. It should be how you find your twin.

And when you find your twin, the question is not whose code wins. Each team
has learned something about its own problem by building: what users really
needed, which part turned out to be hard, what didn't matter after all. Share
that learning, and work out the solution together. The code was the cheap
part. What each team learned about its problem is what it brings to the
table.
