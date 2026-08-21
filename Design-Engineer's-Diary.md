For years now, the idea of a liquid intake tracking app has been sitting somewhere in my head.

I’ve suffered from headaches and migraines for years and eventually realised a lot of it came down to something embarrassingly simple: I wasn’t drinking enough. I’ve tried plenty of hydration apps since. Most sucked. One stuck around mostly because logging liquids directly into Apple Health sucked even more.

So, as designers do, I thought I could make something better. I even made some early concepts in Sketch back in the day, but life took over and the prospect of learning Swift and SwiftUI eventually killed it.

Until this summer.

I recovered the good ol’ Sketch file (granted, the typography has gone quite wonky), looked at what was suddenly possible with AI and thought: screw this, I’m going to make this thing.

<img width="187" height="406" alt="image" src="https://github.com/user-attachments/assets/ffe7a442-8441-4e57-9b58-61cb242ac641" />


## Week 1 — Starting underneath the UI

The first job was simply getting Watered out of my head and into a real software project.

Xcode still lingered on my machine from the old days so a quick new project, connected it to GitHub (yes struggled with all the keys but eventually got there) and fired up Codex for the first time. Linking things properly was suprisingly straight forward once you grant all the (scary) permission. Codex just seems to know what to do from get go. Hour or so later, here we were, planning the first tickets and thinking how we should start. The high-level setup was along the lines of:
- Codex guides, explains and structures code
- Codex doesn't write any physical code (read-only access)
- Codex writes tickets with my review and approval
- Codex keeps documentation up to date as code progresses
- Codex reviews commits before i push
- I write all the code
- I write all the tests
- I challenge what Codex comes up with
- I review documentation and research notes


Based on some good ol' engineering principles, we have decided, Model-first was the way to go. The goal wasn’t to make anything beautiful, as temping as that was. It was to establish the smallest useful version of the system underneath the product.

That meant defining things like drink amounts, drink types and logged drink entries, then beginning to answer basic questions:
- How much have I drunk today?
- What’s my daily goal?
- How much is remaining?
- How far through that goal am I?

### One surprisingly useful early lesson - units.
We initially had hand-written conversion constants before moving toward Foundation’s Measurement<UnitVolume>. It’s a tiny implementation detail from a product perspective, but an important part of learning the material: rather than inventing our own little measurement system, use the primitives the platform already provides.

We also introduced unit tests early.

That was probably the bigger conceptual shift. Instead of repeatedly running the application and checking whether something looked correct, I could start proving that individual behaviours were correct independently of any interface.

By the end of the week, Watered had almost nothing worth showing visually.

But underneath, it had a small working core.

## Week 2 — One litre isn’t necessarily one litre

This week the model started becoming a product.

The most important idea was separating two things that initially sound identical:

liquid consumed and hydration contribution.

If I drink a litre during the day, Watered should tell me I’ve consumed a litre of liquid. That’s simply a fact.

But it doesn’t necessarily follow that I’ve added one litre toward my hydration target.

Different drinks contribute differently. Water, tea, coffee, juice, beer, wine and spirits shouldn’t necessarily be treated as interchangeable coloured versions of the same thing.

That distinction began shaping the architecture.

The model now understands raw liquid totals independently from hydration contribution. Drinks can have reduced contribution, unknown contribution or even negative contribution. We added grouped drink breakdowns and began experimenting with first-pass rules for alcohol.

That also forced us to become more disciplined about where behaviour belongs.

A SwiftUI view can display hydration progress. It shouldn’t be responsible for calculating it.

Likewise, formatting, snapshots and display-ready values don’t all need to live inside the view simply because that’s eventually where they’ll appear.

We kept moving those responsibilities downward until the interface could increasingly ask the model for something meaningful rather than reconstructing that meaning itself.

By the end of the week, that was enough to close the first milestone:

0.1 Core Model

Watered can now represent:

* drink amounts and supported liquid units
* drink types and logged entries
* daily hydration goals
* raw liquid totals
* hydration contribution totals
* remaining hydration and progress
* grouped drink breakdowns
* unknown and negative contribution
* tests covering the main behaviours

More importantly, I trust the model enough to start designing on top of it.

⸻

Finally, some pixels

With 0.1 closed, I’ve started 0.2: Today Screen Prototype.

This is the point where my normal design instincts get to come back into play.

I’ve created reference designs for three moments rather than trying to specify an entire finished application: an empty state, the first drink of the day, and a more continuous-use state.

But even here, we’re trying not to make the prototype too predetermined.

The temporary + button doesn’t simply cycle through those three designed states. It generates random demo drinks in memory.

That means I can keep pressing it and watch the real model produce increasingly messy situations for the interface to deal with.

What happens with seven different drinks?

What gets grouped?

When does the screen become too dense?

What happens when hydration contribution becomes negative?

Those are design questions, but I’m beginning to encounter them inside the working product rather than inside a static representation of it.

Even the random drink generator now lives in its own TodayDemoDrinkSource rather than inside the SwiftUI view. It’s a tiny architectural decision for something that will probably eventually disappear.

But that’s part of what I’m learning.

The prototype can be temporary without the thinking around it being disposable.

⸻

Two weeks in, Watered has gone from an empty Xcode project to a tested hydration engine with its first interface beginning to emerge.

There still isn’t much of an app to look at.

For once, I’m quite happy about that.