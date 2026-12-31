---
postTitle: "For The Love of the Craft"
excerpt: "A reflection on 2026, AI, and keeping myself sane"
date: "2026-12-31"
author: Alex Westerman
slug: "0013"
postThumbnail: "blog_thumb_0013.webp"
postThumbnailAlt: ""
keywords: "artificial intelligence, ai, machine learning, ethics, reflection"
---

As 2026 comes to a close, I try to make the time to reflect on things that have happened in the past year to know what
I want to improve on in the next year; Starting a couple of years ago, I've been using _ref_cycling_ as the medium of
formally expressing this introspective exercise.

This year I've been procrastinating on writing this post.

A _lot_ has happened for me in 2026, more toward the end of the year. In March, I turned 25 years old. In September, I
found out I had diet-based acid reflux that made me feel like shit for weeks until I adjusted. October marks the first
anniversary of starting my home lab and the publishing of one of my longest posts: [_One Must Imagine Sisyphus Happy_](https://faceftw.dev/blog/0012).
October was also when [I voluntarily left my job at Comcast](https://lnkd.in/p/eQ3yp3By) right after finishing a
significant internal project; On the day before I left, [Comcast announced layoffs](https://www.phillyvoice.com/comcast-layoffs-philadelphia-restructuring/)
which affected many parts of the organization including the team I worked on. In November, I started my new job at
Verisign, in which toward the end of the first week I got into an accident in my morning commute because some JACKASS
Maryland driver cut me off on the Capital Beltway, causing me to swerve defensively into the rear of another driver,
totalling my car (no injuries thankfully). This led me into the wonderful world of car shopping while spending 2 hours
commuting on the Metro, which is a _pain_.

```image
src="./car.webp", 523x493
All my homies hate the American Legion Bridge
```

All things considered, I'm still happy with where the end of this year has led me and I'm looking forward to many
things such as the work I will be doing at Verisign or the new adjustments to the home lab infrastructure which I'm 3D
printing a server rack for. I've actually reached 170 lbs for the first time since high school and I'm able to function
with a decent sleep schedule and no caffeine. Even with all the positives, the picture of my totaled car really
captures how I currently feel as this year comes to an end; motivation has been going through sharper ups and downs
this year.
And it's due to AI.

"Why make things if someone who doesn't care about the quality like you do will just rip it off without giving credit
and post it on Twitter claiming 'sOfTwArE dEvElOpMeNt is dEaD?'"

"Why do anything if someone is just going to put your work through AI to blindly criticize or praise your work without
understanding the core problems you want to solve?"

"Am I a good person for now using AI after being forced to use it at work?"

"Is there really nothing I can do to make AI people act more ethically?"

I've asked myself all of these questions throughout 2026, and I still don't have answers for some of these. To try and
find some closure, I started to seriously sit down and do what I do best: open a bajillion browser tabs and do research.
As part of that, I looked at what my AI usage looked like and asked "how do I want to see my relationship with AI change
in 2027?" To start, I think understanding my exposure to AI is an important first step.

## Where AI Fits In My Workflow

In [my 2025 reflection](https://faceftw.dev/blog/0011), I was vehemently against AI usage. Admittedly, it was
hyperbolic in some statements like "I'll quit my job if I'm forced to use AI" (in this economy? seriously past me?).
But the AI mandates at Comcast effectively forced me to start dipping my toes with AI, purely for coding. I took no
classes on "how to prompt good" or any of that snake oil, I simply just started asking questions and defining
implementation plans; its the same approach I use when I learn something new, just play around with the thing and break
stuff. And for the most part, it did "work". The code was decent enough for what I wanted it to do and with the
requirements I gave it, in the time I had to complete tasks.

My initial experience with AI tools was with GitHub Copilot back in late 2022 to early 2023. Back then it only had the
autocomplete feature which would occasionally pop-up structured snippets based on the code you type. The most use I saw
out of Copilot was for my senior project [RetireSimple](https://github.com/RetireSimple/RetireSimple) which I was
effectively the only programmer on. And It was useful with dealing with some of the C# verbosity with all the different
objects and delegates I was designing. I think it was sometime in Spring 2023, I remember writing something and suddenly
Copilot spewed an 80-line completion or something which I accidentally added and then did not realize what it added
reviewing the code. The suggestion was absolute garbage and completely different from the original intent I had with the
implementation, so much so that I disabled Copilot and never turned it back on again. It was a souring experience that
made me extremely skeptical of AI tools, hence why I never really touched them again when ChatGPT and Claude came out.

With my more recent poking with a stick, I mostly confined the usage of AI to my professional work. I originally
limited my usage to just some menial tasks like refactoring, but I soon gathered the confidence to do more complex
tasks like validating design documents and writing full framework modules. I always maintained control in the overall
process, I never left an AI agent unattended and always reviewed what it spat out, even identifying many times where
it was just not correct or producing an optimal response. While I had a more positive view of AI's utility due to this
exposure, I still had significant doubts on many of the claims about AI being "rapidly improving" and how useful it is
without a good human behind the wheel. As a recent example, I've been using it to do work on my laptop's desktop ricing
with [Quickshell](https://quickshell.org) which uses configuration in [Qt QML](https://doc.qt.io/qt-6/qmlreference.html);
the use has primarily been to fix layout issues and fix integrations with system services like [NetworkManger](https://networkmanager.dev/).
For the most part, it was very helpful in diving into QML (one of the markup languages of all time), but I still did
most of the writing and pulling and merging of code by hand. Even the components I took from
[end-4's Quickshell configuration](https://github.com/end-4/dots-hyprland) was pulled in and modified by me.
Overall, I've been more comfortable to use AI in a _**limited capacity in my personal work**_, but I still have
reservations.

```image
src="./fraudshell.webp", 720x85
Ultrakill Layer 8 Vibes
```

One of the biggest concerns I had with my AI usage is [cognitive debt](https://www.media.mit.edu/publications/your-brain-on-chatgpt/),
a phenomenon where people who overuse AI tend to show decline in the skills that they replace with AI. I am only 25
years old; I still have at least 42 years as an engineer before I retire so the last thing I want is to have dulled
skills. Ironically, I was one of those kids who didn't understand why their parents made them learn mental math when
there are calculators, but it's the same principle; I'm now thankful that I was forced to learn it decent enough where
I can do a rough calculation when I'm in a pinch. With coding, troubleshooting, or just knowing how things work, I'd
like to maintain that same flexibility. So when it comes to my AI use, the main function of the AI (agent) is
_**assistive**_: _The AI is never in the driver's seat, it is only allowed to comment on the driving._ Even in that
capacity, I don't use AI unless I'm absolutely stumped, when there are no other resources I can turn to. When
executives at Comcast pushed for Spec-driven development with things like [OpenSpec](https://openspec.dev/), I ignored
it because it abstracts away too much of the development process. Software itself already suffered from an abstraction
hell because people want to take the easier path and get things first to the market, not thinking about the long-term
ramifications of writing everything as a React-based Progressive Web App talking to a Node.JS backend with an ORM
linked to an untuned Postgres database. Like at least put some effort in and figure out the relational DB structure
and make SQL templates.

```editorial
That example was somewhat contrived and not all SaaS products are/were made this way. The point is that very often,
those products are made in a way which (I consider) to be architecturally limiting for growth.

Older software, for all of its UX sins, was often snappier and respected the user by drawing immediately and not
showing a god damn UI skeleton when it was sending a web request.
```

I can continue to complain about software architecture decisions that want to make me punch a wall, but that is counter-
productive and tangential to the point I'm making about AI: _it's sycophantic to the point where it will allow you to
make horrible decisions, and you gradually lose the critical thinking to correct those mistakes._ But surely it's something that can be corrected with better training and more data, right?...

## Great Power and No Responsibility

I had general qualms about AI which I still have to this day: ethics with respect to copyright and intellectual
property, environmental and economic concerns due to rapid data center construction, and (more recently) academic fraud.

The training of AI was done on millions of copyrighted works; even for works in public domain there is no clear
mechanism on how certain works influence the behavior of a model. Over the past six months, [Cloudflare Radar reports
that consistently over 60% of traffic is done by bots](https://radar.cloudflare.com/traffic?dateRange=24w); of the bot
traffic [around 80% of bot traffic is for acquiring training data](https://radar.cloudflare.com/ai-insights?dateRange=24w),
leading to millions of potential violations of attribution clauses in Creative Commons and similar public domain works.
Artists, whose identities are often based on their style, are at odds with AI usually due to their publicly released art
being part of training data without explicit consent. In addition, [Anthropic willing destroys rare books after scanning
simply to be compliant with US copyright law, without even releasing the scan to public archives for preservation](https://en.wikipedia.org/wiki/Project_Panama).
Sure, they are under no obligation to do so, but it is incredibly ironic for a company whose goal is to better the human
race to intentionally gatekeep knowledge. With all of this blatant acquisition of information through dubious means, it
questions why we allow these companies to act criminally selfish, yet [Aaron Swartz was charged and persecuted for
sharing knowledge that was behind paywalls](https://en.wikipedia.org/wiki/United_States_v._Swartz).

```editorial
There is nuance to the case of Swartz, the point about that case was to question what ulterior reasoning can justify
this mass theft, both morally and legally.
```

Another issue is the rapid expansion of data centers and compute for demand that may be exaggerated. The power demand of
all the new servers are either putting [strain on existing electrical grid infrastructure causing shortages or increased
prices](https://www.consumerreports.org/data-centers/ai-data-centers-impact-on-electric-bills-water-and-more-a1040338678/),
or [the addition of on-site power generation increasing pollution in residential areas to the point of significant harm](https://www.politico.com/news/2025/05/06/elon-musk-xai-memphis-gas-turbines-air-pollution-permits-00317582).
Because of this rapid expansion, DRAM and other electronic prices have soared since the writing of this; as an example,
the 32GB of DDR5 RAM I've purchased for my main desktop machine has increased by at least 500% since my purchase in 2024. This has allowed for companies like [Micron, one of the primary manufacturers of memory chips, to exit consumer memory production because they simply get more money from enterprise solutions](https://investors.micron.com/news/press-release/2025/Micron-Announces-Exit-from-Crucial-Consumer-Business-12-03-2025/default.aspx).
This will make personal computing less affordable especially on an entry level given how financially prohibitive it is
for new competitors to manufacture semiconductor chips at scale. To my great concern, these decisions are based off of
demand generated from a [circular economy where big AI and tech companies make deals with each other, often to increase
public hype and garner further investment through FOMO](https://graceblakeley.substack.com/p/the-ai-circular-economy).
Which begs the question, "what happens if the bubble pops?" And the [too big to fail argument should not be the
argument used to bail out these companies](https://en.wikipedia.org/wiki/Too_big_to_fail).

A more recent concern is that related to academics, more specifically the actions of OpenAI and Anthropic acting in
ways that are unprofessional or outright fraudulent. Isolating the fact that [low quality AI-generated studies are
being accepted into significant journals](https://spectrum.ieee.org/ai-generated-scientific-papers), all of the
"bombshell" discoveries that were claimed by OpenAI or Anthropic was often done based on private conversations by
researchers or experts trying to solve the problem. [The first big discovery related to Navier-Stokes is a mess](https://en.wikipedia.org/wiki/Navier%E2%80%93Stokes_priority_controversy)
because it is unclear if OpenAI did or did not include unpublished work from Buckmaster and Alpöge in the training of
internal models which produced a similar if not identical solution. The claims by OpenAI and Anthropic for [disproving
the Exponential Time Hypothesis, a significant pillar in complexity theory, were true but overblown and provide limited
utility to the overall research](https://en.wikipedia.org/wiki/Exponential_time_hypothesis#Claimed_disproofs), as the algorithms described can only work on [galactic scales](https://en.wikipedia.org/wiki/Galactic_algorithm); an apt
analogy is claiming that unemployment on Mars is zero, despite the fact there are no jobs on Mars. Similar claims with
classical and post-quantum cryptography were also made but are also galactic in nature. And the other note is that the
Lean formalizations themselves claiming these "facts" may not actually be watertight. Per Leonardo de Moura, the
creator of Lean, [AI has found bugs which affect the soundness of proofs](https://leodemoura.github.io/blog/2026-8-24-postmortem-for-the-kernel-soundness-bug-hunt/);
while these bugs are patched, there is nothing stopping AI from finding new workarounds to make fraudulent proofs that
look correct from a glance. With all of this, a bigger alarm that should be ringing in everyone's heads is the
_quality_ of the newly generated data. How can they guarantee that the original training data is still clean if bad AI-
generated research leaks into journals which are then used as training data? It's a [low background steel](https://en.wikipedia.org/wiki/Low-background_steel) problem.

```image
src="./galactic_algorithm.webp", 375x507
Nah, that sounds reasonable to implement in my STM32 with 32MB of RAM
```

I'm complaining and ranting a lot here. And I can take this in more political directions if I want to and yell "death
to venture capitalism", yadda yadda. But it's not productive to the conversation about AI as a whole. And it doesn't
actually answer the question that's been in my mind this entire time:

> If I used AI knowing all of the concerning practices and shady operations propping up those services, would I be able
> to accept my decision later in life?

And answering this question is difficult from a "purity" perspective: I've used the tools. I've seen what they can do.
I've seen them be _useful_ to me.

But the strong moral core keeps yelling at me saying "you are an awful person for supporting all of these openly
corrupt institutions you should LowTierGod yourself."

I'm tired boss.

## So What Now?

While writing this post, I saw this [video by Noodle](https://youtu.be/Zy65ejX3lcA) which helped remove a significant
writer's block, as well as give a good compass on how I want to treat AI. While the focus was on AI and art-related
disciplines, the core thing that stuck out was contextualizing the problem that AI companies want to solve: efficiency.
_They don't care how things are made and these companies see the process of making things as a bottleneck._

I learned about computers and programming by taking things apart and breaking (too many) things. Some of my earliest
exposure to actual internals was mucking around and swapping old desktop PC components around to see if it made a 2000s
PC any "cooler". I gradually learned how the computer thinks, how to tell it to do things (more informally, before
college). I always felt a "magic" to just going into a terminal and typing shit that spews out gobbledegook that I
don't understand; even now when I understand most of the output I still find it magical. _**The magic of learning the
process and executing it is why I made my home lab in the most difficult way possible. That magic is why I choose to
learn (even at a high level) about things I'm not entirely comfortable in. This magic is what makes my life
<u>enjoyable</u>**_. I'm not going to let some dumbass on Twitter using some clanker chat-gippity grok sexy mode take
that away from me and claim that engineering is solved. That being said, I can't deny the utility of AI. There are
times where I wish I could have asked a simple question to point me in the right direction. There are so many times
where I'm trying to debug a build error in a Nix derivation and I just wanted to paste the error into Claude and ask
what GCC change could have caused it. As much as I hate Anthropic, OpenAI, Microsoft, etc, _they are providing an
arguably useful service_.

So given this, I've made a general set of policies around how I will use AI for software development, both
professionally (within employer rules) and personally:

- I'm only using AI if I'm stuck on something that isn't easy to fix. This does not include tedium.
- When asking the AI, I'm gearing the prompt to point me in a direction that will get me unstuck.
- Using AI search tools like Google AI, I will always look at the sources used for summary and evaluate the quality and
  legitimacy of the information
- I will not be paying for AI beyond the free credits I get with my GitHub Pro subscription
- If local models become more feasible to run, I will take the time to set it up and use that instead of services like GitHub Copilot

_**I'm also explicitly against the use of AI in artistic pursuits of any kind**_ and will elect to either create the art myself or commission an artist to make it. This blog is a form of art, so anything published on `ref_cycling` I will solemnly guarantee I wrote with my own words and created with no machine generation. I find it difficult to make a true connection when viewing AI generated art because it feels sterile to the point that it seems alien. Ironically, all the attempts to improve the art generated by the model feels like it's lobotomizing the humanity out of the model; remembering the original [Will Smith eating sphaghetti video](https://en.wikipedia.org/wiki/Will_Smith_eating_spaghetti_test),
it feels like watching an incoherent YouTube Poop, not realizing it would become a benchmark of how well a model can
generate videos of skinwalkers. I'd rather pick up a pencil and make a shit drawing that at least speaks to me than
have a chatbot generate something in "studious ghiblee" style. I like making things and breaking shit, even if some parts are tedious or the final product is a mess. I will always be proud of (most) of my work, if not the effort I put
behind making it what it is.

```Editor's Note
If you want an example of work that I'm not proud of but was still happy about the time spent on it, take a look at
[OpenCryptoBench](https://github.com/FaceFTW/OpenCryptoBench).

It is a terribly written Java-based benchmark for different cryptographic algorithms. There are many flaws in the
benchmark methodology. I refuse to read the Java I wrote as a high-school student in fear that I've committed a sin. But I vividly remember learning the high-level details about cryptography while making it, which was really cool and still decently useful to this day.

Not all projects need to be polished. They just need to be interesting to someone who cares.
```

Admittedly, this policy is very much self-enforced. And perhaps it will change over time. The main goal of this policy
is to allow for reasonable use cases for AI while minimizing the amount that these AI labs can profit from my money and
data while they continue to operate unethically. Regardless, by setting these guidelines for myself, I can mentally
adjust to whatever future happens with or without AI. I'm positioning myself for the long haul, and I know that 2027
will be one hell of a year in that journey.

> "Make it idiot-proof, and someone will breed a better idiot."
> <br/>
> -- Oliver Elphick
