+++
title = "Building with AI: learning vs. delegation"
date = 2026-12-05
summary = "Define your goals before you start with AI"
tags = ["ai", "learning"]
draft = false
+++

I've been using AI to help me build new projects, learn new topics and skills, and generally improve life for a few years, but until recently I was applying it haphazardly, trying to figure out *exactly* how.

That's not to say nothing useful got built or that I didn't learn anything new from the tools, but I was without a real strategy. I fell into the trap many have fallen into: I used AI as a force multiplier and an acceleration tool.

But what does that do for **me**? It does make me "better" at my job, but it does not make me a better engineer. This is the crux of it for me.

I recently had some time off and struggled with this when I came back. We did a lot of useful work quickly before my leave, and getting back into it was difficult. On top of that, the field and team moved quickly, so I needed to grasp new ideas when I returned. That combination gave me insight into the big mistake I had made with AI.

I didn't have a plan. And I needed one. We all do.

It comes down to being intentional about the goals of the project before you touch the code or engage an agent. The very first step is to decide whether you intend to learn or delegate, and exactly how much of each. Use AI to achieve that goal accordingly.

## Three projects, three answers

In addition to my experience at work, three projects crystallized this idea for me.

1. **[Spindle](https://github.com/JG3233/spindle)** is an RSS reader app I wrote to learn about RSS, [Go](https://go.dev), and [WebAssembly](https://webassembly.org) (Wasm). Built entirely by Claude.

Spindle works now. I hosted it with [Fermyon](https://www.fermyon.dev/) and use it almost daily to read new posts from folks I've started following. And I like this much better than newsletters or other roundup tools. I'm in control and can just tell Claude I want to change something about the app if I don't like it.

The kicker is that I had Claude write me some explanatory docs on the three things I wanted to learn: RSS, Wasm, and Go. I read them all, but I couldn't tell you much about them aside from RSS. It's simple enough that I picked up the basics this way.

Otherwise I didn't learn much, but I do have a useful tool out of it!

2. **Gil's Garage** (this site). Built by working with Claude.

I placed a lot more emphasis on understanding the code with the Garage, but I was still a novice at Go. I let Claude do more of the work than I probably should have, but I walked through each line of the finished product to make sure I understood everything and could fine-tune it from the security angle.

All in all, it was a good, not great, learning experience. The main problem was that I didn't do that much **doing**. I came up with the ideas, had Claude write the syntax, and went from there. I get it, but I didn't learn Go and it took me a long time to read code I didn't write. It came from a large language model (LLM), after all, so stylistically it was less familiar.

3. **[Advent of Code](https://adventofcode.com) (AoC)**. [Problems I solved myself in Go](https://github.com/JG3233/advent_of_code), with gentle educational nudges when stuck.[^nudges]

Advent of Code was the *Eureka!* moment. Frustrated by the lack of learning from my previous attempts, I buckled down and (somewhat begrudgingly) resigned myself to using AoC as the place to actually *learn Go*. Third time's the charm!

Imagine my surprise at the joy I had when I designed an algorithm to solve the problem, and then simply invoked Go to write it out. I needed help getting the syntax right and learning patterns like [table-driven tests](https://go.dev/wiki/TableDrivenTests), but damn if it wasn't satisfying.

I had the most fun by far. I wrote the least code overall (these are puzzles, not full tools), but I stuck with it day after day. But more than that, I was getting it. I understand the Go idioms and idiosyncrasies. I appreciate Go more. And it feels like craftsmanship. It took time and **investment**, and I was rewarded for it.

| Project | Goal | How I used AI | What I got out of it |
|---|---|---|---|
| Spindle | Learn RSS, Go, and Wasm | Built entirely by Claude | A useful tool, but I didn't learn much |
| Gil's Garage | Understand the code | Built by working with Claude | A good, not great, learning experience |
| Advent of Code | Actually learn Go | Solved myself, with gentle nudges when stuck | I was getting it |

And it finally clicked. I'd been doing AI all wrong.

## The decision at the start

That leads to what's really the most important part. We need to think ahead. Not just about the project, but about how I'm going to use AI to build the project in a way that is most beneficial.

- What am I trying to do here?
- Do I just need this tool to work once?
- Is it safely considered a throwaway?
- On the other hand, *maybe* this will be something I want to build on later?
- Am I just interested in learning?
- Is this better served by a hybrid approach, where I use something like spec-driven development?

Fundamentally, 1) what do I want to get out of this session, and 2) what results do I need from it?

As an example, my projects spanned this spectrum and made this clear to me. Spindle was delegate, the Garage was in between, and AoC was learn.

![Diagram: a new project or feature leads to the question "Am I here to learn it, or do I just need the result?" One branch, Learn, means practice and implementation with AI as a tutor. The other, Delegate, means you still own the code: CI, scanners, a design spec, and human eyes on auth and secrets. A dashed arrow loops back to the question: revisit every time you touch it.](/img/learn-or-delegate.svg)

### Revisit the call

Notably, this isn't a one-time decision. We should think about this every time we reopen a codebase to build a new feature or solve an important bug. Projects drift and tools mature. Sometimes they make this decision for you by becoming load-bearing or internet-facing. We make a new decision on the amount of attention we are giving a project every time we touch it.

And crucially, when in doubt, err on the side of the investment mindset (a nod to [*A Philosophy of Software Design*](https://www.goodreads.com/book/show/39996759-a-philosophy-of-software-design)). This keeps the code human-readable, well-structured, and maintainable for yourself and agents alike. It keeps the overall design sane. And it's a slippery slope. Once a project is slop-ified, it can be tough to undo with a refactor.

Projects that are more than just personal tools *deserve* this level of attention. It was the standard before AI and remains the standard today.

## If you're here to learn

If the goal is to learn, then more AI or cool tools can actually be a detriment. Time is better spent on good old practice and implementation with small nudges as needed.

I recently added [Rex](https://www.superlogical.com) to my repertoire, a seriously slick terminal multiplexer with a server, so I can get my terminal on my phone over [Tailscale](https://tailscale.com) and manage agents. It was designed just for that, and it's awesome.

**But this doesn't make me a better engineer.**

I don't need a software factory for my personal projects and tools where I'm learning something new. It is fun, and it makes sense for some bigger projects with the right configuration,[^try] but it will not teach you much of anything.

And if we are to continue improving individually as engineers and be able to complement AI (and we do need to!), learning is still paramount. I learned a bitter lesson this past year because I stopped doing just that (learning) by outsourcing it too much to AI.

### Using AI as a tutor instead

Claude is an extraordinary tool, and it **can** fill gaps in your knowledge easily during the process, but knowledge and skills are different in this regard. Skills require practice, implementation, and building. It can still be great for nudging us along as we need help, but the allure of outsourcing our thinking to it is extremely strong. It **will** just hand you the answer.

The best way to handle this is to invoke a skill or workflow to make sure it does what you want. There are still gotchas: some tools will even suggest your next response, which is often the answer to the questions you had it ask in an attempt to quiz yourself! However, if you really want to learn and have AI as a tutor, you need to use something like [`/grill-me`](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) or [`/socratic-tutor`](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) regularly and intentionally.[^goedecke] These are the ones I currently use, but I plan to keep tweaking them myself to get exactly the behavior I want.

## If the goal is the product

If the goal is to delegate, then **you still own the code.**

The biggest problem is that AI can produce code that does have value at a rate that makes humans the bottleneck. It is feasible that not reading the code is actually an acceptable way to develop quickly. How much code we as subject matter experts (SMEs) can actually read varies by codebase, but this is only going to accelerate.

If this approach is intentionally chosen, we need to compensate somehow. It is irresponsible to not read the code at all, but we can use tools to our advantage. Projects should have mature CI steps, scanners, tests, and some form of design spec that agents follow. There should be a style guide that the agents follow to produce something readable.

For example, Go helps a lot with this by having strict formatting requirements, but other languages can do the same with strongly opinionated style guides that the agent should always follow.

- Create a pre-commit hook (or IDE plugin) to format the code and to limit [cognitive complexity](https://github.com/uudashr/gocognit).
- Use tools like [ShellCheck](https://www.shellcheck.net) or [`go vet`](https://pkg.go.dev/cmd/vet) to scan the code.
- Languages like Terraform should have [validation](https://developer.hashicorp.com/terraform/cli/commands/validate), and git forges like GitHub offer [Dependabot](https://github.com/dependabot).

On top of tooling, invest in the code by spending time on the preliminary design. [Spec-driven development](https://www.ibm.com/think/topics/spec-driven-development) or [domain-driven design](https://martinfowler.com/bliki/DomainDrivenDesign.html) can help inform the agent on what the north star is, helping to limit drift and actually build the thing you planned on. Write this in a place like `DESIGN.md`, then reference it in your `AGENTS.md`.

Speaking of `AGENTS.md` files, include security rules for your codebase and practices your agents should follow. This can enforce style, design, and security practices that your team wants or needs to maintain.

In addition, and especially when agents produce massive PRs,[^prs] use other tools to help keep your high-level understanding of the codebase synchronized with reality as much as possible. [Visual Explainer](https://github.com/nicobailon/visual-explainer) and [Archify](https://github.com/tt-a1i/archify) are two that can help in this manner. As an aside, documentation still needs to be **human**-readable. AI will gladly write extensive documentation for you and itself, but part of the design is to clearly specify what docs are for the agent and what docs are for humans.

Tests are also now cheap, but with the agent in charge they can give a false sense of security. Table-driven tests and code coverage tooling can help combat this, but overall this is still a bit of an open question in my eyes.

These are all commonly used, but they are a necessity for agent-based development.

Although we may agree not to read all the code, that doesn't mean we should read none of it. These practices will help keep the code readable and digestible, but certain parts of the code should have more scrutiny. Anything that touches auth or secrets should require human eyes to verify.

## Wrap-up

As you might have picked up on at this point, I'm still freshly influenced by [*A Philosophy of Software Design*](https://www.goodreads.com/book/show/39996759-a-philosophy-of-software-design) by John Ousterhout. And it has left me thinking about maintaining an identity as a strategic programmer in the age of AI. I have been the "tactical tornado," and I've seen the mess it causes firsthand. (Stay tuned for more on my takeaways from the book!)

Even though I've set out here to help early-career engineers not unlike myself, I think this spans the gamut. Senior and staff engineers probably already get this inherently, but learning never stops. I still consider myself a student and love learning. I've had the great pleasure of rediscovering that joy recently, but in modernity it requires a much higher level of discipline. 

AI can be a great tool, but you have to either let yourself learn or invest in the product up front. That means using AI intentionally and with a plan.

Plan your work. Invest in yourself. Flourish.

✌️

### Currently
- **Reading:** [Thus Spoke Zarathustra](https://en.wikipedia.org/wiki/Thus_Spoke_Zarathustra), Friedrich Nietzsche
- **Studying:** Go
- **Watching:** [The Altruists](https://en.wikipedia.org/wiki/The_Altruists)

#### A note about AI use
AI was used in the creation of this post as a reviewer, formatter, and presentation guide. All voice and words are my own.

[^goedecke]: I subscribe to Sean Goedecke's [idea](https://www.seangoedecke.com/you-have-to-be-disagreeable-to-use-ai-well/) that you should never accept more than half of your agent's suggestions.
[^nudges]: Similar to a Google search or Stack Overflow lookup in the pre-AI era.
[^try]: Something I do intend to try.
[^prs]: Which we really *should* try to limit.
