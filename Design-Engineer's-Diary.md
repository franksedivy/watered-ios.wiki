For years now, the idea of a liquid intake tracking app has been sitting somewhere in my head.

I’ve suffered from headaches and migraines for years and eventually realised a lot of it came down to something embarrassingly simple: I wasn’t drinking enough. I’ve tried plenty of hydration apps since. Most sucked. One stuck around mostly because logging liquids directly into Apple Health sucked even more.

So, as designers do, I thought. Could I make something better? Ish... I made some early concepts in Sketch back in the day, but life took over and the prospect of learning Objective-C and then later Swift with SwiftUI eventually killed it.

**Until this summer.**

I recovered the good ol’ Sketch file (granted, the typography has gone quite wonky), looked at what was suddenly possible with AI and thought: screw this, attempt. no. 5 — I’m going to make this thing!

<img width="187" height="406" alt="image" src="https://github.com/user-attachments/assets/ffe7a442-8441-4e57-9b58-61cb242ac641" />


# Week 1 — Starting underneath the UI
Written: `07.08.2026`

The first job was simply getting Watered out of my head and into a real software project.

Xcode still lingered on my machine from the old days so a quick new project, connected it to GitHub (yes struggled with all the public/private keys but eventually got there) and fired up Codex for the first time. Linking things together was suprisingly straight forward once you grant all the (scary) permissions. Codex just seems to know what to do from get go. Hour or so later, here we were, planning the first tickets and thinking how we should start. The high-level setup was along the lines of:
- Codex suggests and explains code and generally guides
- I challenge what Codex comes up with
- Codex never writes any physical code (read-only access to the repo)
- I write all the code and tests by hand and maintain the project
- Codex writes tickets with my review and approval
- Codex keeps documentation, wiki and research up to date as code progresses
- Codex reviews commits before i push

Based on some good ol' [engineering principles](https://medium.com/@mohamed.elsaeed276/solid-swift-5-principles-for-clean-safe-and-maintainable-code-09892fac9479), we have decided, [Model-first](https://www.incredible-web.com/blog/model-first-vs-code-first) was the way to go. The goal wasn’t to make anything beautiful, as temping as that was. It was to establish the smallest useful version of the system underneath the product. I dusted off the [Big Nerd Ranch books](https://www.oreilly.com/library/view/objective-c-programming-the/9780133491920/) and used them to tell Codex how i enjoy learning and what lessons i already have under my belt. Their Objective-C Programming Guide i highly recommend (will make you weep how complicated things were back in the day - memory management anybody?). The C concepts are wild in today's day and age but it's a great intro into programming.

Back to the project, it really just meant defining some basics - things like drink amounts, drink types and logged drink entries, then beginning to answer basic questions:
- How much have I drank today?
- What’s my daily goal?
- How much is remaining?
- How far through that goal am I?

## One surprisingly useful early lesson - units.
We initially had hand-written conversion constants before moving toward Foundation’s Measurement<UnitVolume>. It’s a tiny implementation detail from a product perspective, but an important part of learning the material: rather than inventing our own little measurement system, use the primitives the platform already provides. Watching WWDC sessions started to pay off right at the beginning.

## Second very useful lesson - test driven development
That was probably the bigger conceptual shift. Instead of repeatedly running the application and checking whether something looked correct. Very much what i was used to from the past. I could start proving that individual behaviours were correct independently of any interface. Writing the test taught me to actually understand the code i've written and how it works. I actually spent most time writing tests this week than actual functional code.

By the end of the week, Watered had almost nothing worth showing visually. But underneath, it had a small working core and an AI workflow that actually worked and really suited my style.

***

**As a Design Engineer, your first week, two or three may very well be spent in code, understanding, setting things up and getting going rather than pushing pixels or speaking to the user. One to get comfortable with...**

# Week 2 — One litre isn't one litre
Written: `21.08.2026`

This week the model started becoming a product. The most important idea was separating two things that initially sound identical: **liquid consumed** and **liquid towards your hydration**. If I drink a litre during the day, Watered should tell me I've consumed a litre of liquid. That's simply a fact. But it doesn't necessarily follow that I've added one litre towards my hydration target.

Different drinks contribute differently. Water, tea, coffee, juice, beer, wine and spirits shouldn't just be treated as coloured versions of the same thing.

That distinction started shaping the architecture.

The model now understands raw liquid totals independently from hydration contribution. Drinks can have reduced contribution, unknown contribution or even negative contribution. We added grouped drink breakdowns and began experimenting with first-pass [rules for alcohol](https://github.com/franksedivy/watered-ios/blob/main/Docs/Research/Historical-Research-Notes.md#first-alcohol-model-recommendation).

## First lesson of the week: the view shouldn't have to think
This also forced us to become much more disciplined about where behaviour belongs.

A SwiftUI view can display hydration progress. It shouldn't be responsible for calculating it. Likewise, formatting, snapshots and display-ready values don't need to live inside the view simply because that's eventually where they appear.

We kept moving those responsibilities down until the interface could increasingly ask the model for something meaningful rather than reconstructing that meaning itself. By the end of the week, that was enough to close the first milestone: **`0.1 Core Model`**.

Watered can now represent:
- drink amounts and multiple liquid units
- drink types and logged entries
- daily hydration goals
- raw liquid totals
- hydration contribution totals
- remaining hydration and progress
- grouped drink breakdowns
- unknown and negative contribution
- tests covering the main behaviours

More importantly, I trust the model enough to start designing on top of it.

## Second lesson of the week: let the *materials* influence each other
This was the fascinating bit for me as a designer.

When I _finally_ moved back into Figma, I wasn't starting with a blank canvas and imagining how the product might behave. I'd spent a week inside the model. I understood its rules, edge cases, different states and the information the interface would eventually need to communicate.

So the *code started influencing the design*. Then the design raised questions about the model. Building those designs in SwiftUI exposed states I hadn't considered. Running the actual prototype created combinations I would probably never have drawn in Figma and let engineers to figure (or eventually come back to design to ask for another iteration).

And back around we went. I'm used to a workflow where design eventually becomes build. What I'm discovering here feels much more fluid: **design and build intertwining, each material continuously influencing the other.**

Less *design → build*. More *design ↔ build*. **Imagine that...**

⸻

Finally, some pixels

With [0.1 released](https://github.com/franksedivy/watered/releases/tag/0.1_Core-model) and closed, I’ve started [0.2: Today Screen Prototype](https://github.com/franksedivy/watered/milestone/2).

This is the point where my normal design instincts got to come back into play. Low fidelity and polish designs for three moments rather than trying to specify an entire finished application: an empty state, the first drink of the day, and a more continuous-use state.

<img width="75%" alt="image" src="https://github.com/user-attachments/assets/bf6aa953-50d7-48fd-9759-b25c1ff3446f" />

But even here, we’re trying not to make the prototype too predetermined. The temporary `+` button doesn’t simply cycle through those three designed states. It generates random demo drinks in memory. That means I can keep pressing it and watch the real model produce increasingly messy situations for the interface to deal with.

- What happens with seven different drinks?
- What gets grouped?
- When does the screen become too dense?
- What happens when hydration contribution becomes negative?

Those are design questions, but I’m beginning to encounter them inside the working product rather than inside a static set of Figma artboards. Even the random drink generator now lives in its own `TodayDemoDrinkSource` rather than inside the SwiftUI view. It’s a tiny architectural decision for something that will probably eventually disappear.

But that’s part of what I’m learning. The prototype can be temporary without the thinking around it being disposable.

Two weeks in, Watered has gone from an empty Xcode project to a tested hydration engine with its first interface beginning to emerge. There still isn’t much of an app to look at. For once, I’m quite happy about that.

# Week 3 — The AI / UI strikes back and I refactor, refactor … and refactor

Week 3 hit _hard_. Codex doesn’t have much sympathy for keeping things simple and well organised (despite me telling it a few times), and adding SwiftUI into the mix didn’t exactly help. There seem to be 100 different ways to skin a cat and Codex is quite happy to explore most of them, so rework, refactoring and manual tweaking took up most of the week. Thank god for years of CSS, the language felt vaguely familiar, but boy is its version of the “box model” a different beast.

Things did start on a pretty exciting note, though. Seeing the barebones UI finally working and talking to the model, pressing something and watching the actual product respond on screen, was a massive win moment. After two weeks spent mostly underneath the interface, it suddenly started to feel real and, more importantly, actually doable.

<img width="187" alt="Simulator Screen Recording - iPhone 17 - 2026-08-24 at 11 21 03" src="https://github.com/user-attachments/assets/f616914d-c150-41da-a582-bf2afeb58a58" />

## First lesson of the week: temporary doesn’t mean disposable

UI needs architecture. That was true back in my front-end engineering days and, turns out, it’s still true today. Possibly even more so in SwiftUI, where views can very quickly become a dense mixture of state, logic, helpers, formatting and layout.

This is where things started to go wrong rather quickly. We were building a prototype, so the agent treated much of the code as disposable. Despite the principles we’d established at project level, I eventually found myself staring at a 600+ line view containing a hodge-podge of responsibilities that was increasingly difficult to navigate, let alone explain. That was probably the clearest lesson from 0.2: temporary behaviour does not mean disposable structure.

Most of it went down the drain. What followed was a fairly brutal refactor: restructuring the project, deciding how views should be split, pulling responsibilities into individual files and establishing much clearer rules around what belongs where.

The refactor felt like a massive setback at first. You’re technically not moving forward; you’re dumping hours of effort only to do the same thing again, hopefully better. But I think that’s slightly the wrong way to look at it. I couldn’t really have known what the right structure was until I’d built enough of the wrong one to understand the problem. Refactoring became less about redoing the work and more about reaching the point where I finally understood the thing well enough to structure it properly.

And, importantly, the result made everything afterwards substantially easier to reason about.

```
State. Configuration. Derived data. Screen mode. Body. Actions.
```

## Second lesson of the week: not every detail deserves the fight — yet

It’s the little things that we designers do that can be so damn hard to pull off as an engineer. We insist on them because collectively they make the whole thing feel cleaner and more considered, but from the other side of the fence there can be some solid hair pulling involved.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/5fbcddad-116d-4a0a-877c-f8ba9b9d1fa7" align="center" />

I have a tendency to (over)use the golden ratio when scaling units, especially around prominent or leading figures. It’s always looked tidier to my eye and easier to read. Anyway, not a big deal, I thought. Straightforward formula. But separating the units from their values in the model resulted in an explosion of complexity, half a day of frustration and ultimately backing out, dumping the code and letting it be.

There was a useful bit of pragmatism hiding in that failure. My designer brain says that if a detail matters, we should get it right. Engineering adds another question: does it matter enough right now to justify the complexity it introduces into the system?

Sometimes the answer is simply no. That doesn’t mean giving up on craft or accepting something mediocre. I’m beginning to think craft also means understanding the cost and timing of a decision — knowing which details are worth fighting for now and which are better left until the surrounding system is ready for them.

This one wasn’t. And return we shall.

## Third lesson of the week: use the platform until it gives you a reason not to

Told you, this was a rough ride. Why not break the rule of two in my third week and come up with a third lesson?

Tab bars, buttons, glass effects, status bar colours and all those little iOS behaviours that look completely effortless in Apple’s own apps became another source of fun. I’ve always liked building on top of the default, fitting in before standing out, but even slight customisation comes with a bill. This week it sometimes felt like the more subtle the customisation, the bigger the bill.

The most useful direction ended up being the least glamorous one: fall back to native SwiftUI and iOS patterns first. Use the default TabView. Use sheets. Use native controls. Then deviate when the product gives you a good enough reason to.

I used to think of native components largely as an implementation shortcut, but I’m beginning to see them slightly differently through this process. The platform itself is another material. It comes with behaviours, conventions and constraints that should be allowed to influence the design, just as the model started influencing the interface last week. Rather than designing something in isolation and then wrestling SwiftUI into reproducing it, there is something much more interesting in letting iOS have a voice in what the product becomes.

Custom UI can still win. It just doesn’t need to win by default.

## The real win this week

Despite all the refactoring, backing out and occasional swearing, Today became a real screen. It could show drinks and progress, handle different states, respond to the number of drinks logged and, perhaps most satisfyingly, it ran on my actual iPhone.

***

**Interface work in SwiftUI turned out to be a whole new bag of challenges, but the week ultimately came down to a few things: knowing when a visual detail is worth fighting for, knowing when the code structure is telling you to stop, knowing when the platform should lead, and knowing when to commit before you lose half a day of work to your own enthusiasm.**

**It wasn’t quite the week of progress I imagined going into it, but I suspect it was a more useful one.**