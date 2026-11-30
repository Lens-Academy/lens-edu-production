---
id: 'df70ce9d-178c-4345-9043-88e346018056'
title: Nested callouts demo
tldr: Put whole segments inside a callout, nest callouts as deep as you like, and see the same box appear around a question inside an article.
summary_for_tutor: "Formatting-only demo of callouts as containers. It shows a callout tag around segments holding text, a nested collapsed hint, a question, an article excerpt and a widget, and explains that the same box appears around elements inside an article body. No learning assessment."
duration_minutes: 5
---

#### Text
content::
\## Callouts around segments

A callout can hold whole segments. Open it with `<callout title="Title">` on a line of its own, with `tone` and `collapse` as settings in the tag, put any segments inside, and close it with `</callout>`. Callouts nest as deep as you like; every `</callout>` closes the innermost open one. The title is optional, and so are both settings. `collapse="open"` makes a box foldable and shows it open; `collapse="closed"` makes it foldable and shows it closed.

Source:

```md
<callout title="Exercise" tone="blue" collapse="open">

#### Text
content:: Read the hint only if you need it.

<callout title="Hint" tone="amber" collapse="closed">

#### Text
content:: Think about who profits from hiding.

</callout>

#### Question: Open
id:: 1ed4f9b8-b455-4a94-9142-72ad0a2df836
content:: Which actor has the strongest incentive to hide?
optional:: true

</callout>
```

Result:

<callout title="Exercise" tone="blue" collapse="open">

#### Text
content:: Read the hint only if you need it.

<callout title="Hint" tone="amber" collapse="closed">

#### Text
content:: Think about who profits from hiding.

</callout>

#### Question: Open
id:: 1ed4f9b8-b455-4a94-9142-72ad0a2df836
content:: Which actor has the strongest incentive to hide?
optional:: true

</callout>

#### Text
content::
\## Five folded boxes deep

Five closed callouts inside each other, with a question at the bottom. Every `</callout>` closes the innermost open box, so the chain ends with five closers:

<callout title="Level 1" tone="blue" collapse="closed">

#### Text
content:: First level. Open the next box.

<callout title="Level 2" tone="green" collapse="closed">

#### Text
content:: Second level.

<callout title="Level 3" tone="amber" collapse="closed">

#### Text
content:: Third level.

<callout title="Level 4" tone="purple" collapse="closed">

#### Text
content:: Fourth level.

<callout title="Level 5" tone="red" collapse="closed">

#### Question: Open
id:: 88032ef8-bc1d-435f-8ac2-9fef7dfa3138
content:: You made it to the fifth box. What would you put this deep in a real lens?
optional:: true

</callout>

</callout>

</callout>

</callout>

</callout>

#### Text
content::
\## Any segment goes inside

Article excerpts, videos, widgets, chats and roleplays sit inside a callout the same way. This box holds an article excerpt followed by a widget:

<callout title="Read, then try" tone="green">

#### Article
source:: [[../articles/Article annotation and text collapse demo]]
from:: "This short article exists"
to:: "article media treatment"

#### Widget
source:: [[../widgets/ai-2040-deal-timeline]]

</callout>

#### Text
content::
\## Long boxes keep their title on screen

While you scroll through a long foldable box, its title row stays at the top of the screen until the box ends. That row holds the fold button, so you can close the box from anywhere inside it. Closing it from there scrolls the page back to the closed box. A box that cannot fold keeps its title in place. A box inside a box pins its title just below the title of the box around it, and an omitted part of an article pins its `[...]` bar below both.

<callout title="Outer box" tone="blue" collapse="open">

#### Text
content::
This is the outer box. Scroll down slowly and watch the row that says "Outer box". It stays at the top of the screen while any part of this box is on screen.

The text in this box is only here to make the box long. A real lens would put an exercise here, or a reading with its questions, or a worked example that takes more than one screen.

When the end of the box reaches the top of the screen, the title row leaves with it. It never covers the text that comes after the box.

<callout title="Inner box" tone="green" collapse="open">
This box sits inside the outer box. Its title row pins just below the outer title, so both stay readable while you scroll through it.

Close this inner box from its pinned row to see the page scroll back to where the box starts.

<hide>
This text was hidden behind a `[...]` bar. While it is open, the bar stays below the two titles above it.

<callout title="Box inside the hidden text" tone="amber" collapse="open">
A third box, inside the hidden text, inside the inner box, inside the outer box. Its title stays on screen below the other three rows while you read this box.

It works the same way at any depth. Each row pins below the rows of the boxes it sits in, and each row leaves together with the end of its own box.

This last paragraph gives the box enough length to scroll through.
</callout>

The hidden text ends here.
</hide>

The inner box ends after this paragraph.
</callout>

Back in the outer box. The inner title has left the screen with the end of the inner box, and the outer title is still pinned.

The outer box ends after this paragraph.

</callout>

#### Text
content::
\## Callouts inside articles

Inside an article body, `<callout>` works the same way. A callout that holds only prose stays plain markdown. A callout that holds an element (a `<clip>` video import, a `![[../widgets/name]]` embed, or a `<question>` block) is drawn as a box around the whole element, and the box follows the excerpt into every lens that embeds it. The **Article presentation demo** lens shows a question inside a callout inside an article.

The same tag works inside a `content::` field, where the box holds only text, and around `####` segments, where it holds segments.

#### Chat
instructions:: The learner has just seen a formatting demo of callouts as containers. If they ask, explain when to box segments (exercises with hints, optional side quests, grouped checks) and when plain prose callouts are enough. Keep it short.
