---
id: 'e6b3badb-3839-4a7f-89ba-3f4191dcbf81'
duration_minutes: 8
title: Authored content features demo
tldr: See how Lens-authored text can use hidden sections, annotations, footnotes, callouts, Markdown, and math.
summary_for_tutor: "Formatting-only demo of shared authored-content features. It demonstrates inline and block hidden text, inline and block Lens notes, Markdown and Lens footnotes, static and collapsible callouts, nesting, normal Markdown, and LaTeX math."
---

#### Text
content::
\## Standard Markdown and math

Lens-authored text supports normal **Markdown**, including *emphasis*, [links](https://lensacademy.org), lists, blockquotes, code, tables, and headings.

- Lists work normally.
- So does inline code such as `x = 2`.

Inline math renders with dollar delimiters, for example $E = mc^2$. Display math uses double dollars:

$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$

\## Hidden text

Use `<hide>…</hide>` inside a sentence for a short inline omission.

Reveal this <hide>hidden inline explanation</hide>.

Put `<hide>` and `</hide>` on lines of their own for one or more omitted paragraphs:

<hide>
This whole block starts hidden.

It can contain multiple paragraphs.
</hide>

\## Lens annotations

Use `<note>…</note>` inside a sentence for an inline Lens annotation: <note>This note stays visible beside the surrounding text.</note>

Put `<note>…</note>` on a line of its own for a one-line block:

<note>This note gets its own line.</note>

Put `<note>` and `</note>` on lines of their own for a multiline annotation:

<note>
This is the first paragraph of a longer Lens note.

This is the second paragraph.
</note>

\## Footnotes

Standard Markdown footnotes work in Lens-authored text[^author-note]. Lens-added footnotes use `<footnote>…</footnote>`: <footnote>This is extra context added by Lens</footnote>.

\## Callouts

Use one `<callout>` tag for exercises, definitions, remarks, warnings, hints, solutions, and other highlighted course content. Titles are free text.

Source:

```md
<callout title="Definition" tone="purple">
A **local minimum** is a point whose value is no greater than values at nearby points.
</callout>
```

Result:

<callout title="Definition" tone="purple">
A **local minimum** is a point whose value is no greater than values at nearby points.
</callout>

Available tones are `neutral`, `blue`, `green`, `amber`, `red`, and `purple`.

Source:

```md
<callout title="Exercise" tone="blue">
Why can a local minimum differ from a global minimum?
</callout>

<callout title="Warning" tone="red">
Do not infer global behavior from local information alone.
</callout>
```

Result:

<callout title="Exercise" tone="blue">
Why can a local minimum differ from a global minimum?
</callout>

<callout title="Warning" tone="red">
Do not infer global behavior from local information alone.
</callout>

The title is optional for both static and collapsible callouts.

Source:

```md
<callout>
This untitled callout is always visible.
</callout>

<callout tone="neutral" collapse="closed">
This untitled callout starts closed.
</callout>
```

Result:

<callout>
This untitled callout is always visible.
</callout>

<callout tone="neutral" collapse="closed">
This untitled callout starts closed.
</callout>

Add `collapse="closed"` to start closed. Use `collapse="open"` to start open while allowing the learner to close it.

Source:

```md
<callout title="Hint" tone="amber" collapse="closed">
Compare which points each definition quantifies over.
</callout>

<callout title="Worked solution" tone="green" collapse="open">
A local minimum compares a point with nearby points. A global minimum compares it with every point in the domain.
</callout>
```

Result:

<callout title="Hint" tone="amber" collapse="closed">
Compare which points each definition quantifies over.
</callout>

<callout title="Worked solution" tone="green" collapse="open">
A local minimum compares a point with nearby points. A global minimum compares it with every point in the domain.
</callout>

\## Nesting

Tags can be nested: put the inner tags between the outer ones. Each closing tag closes the innermost open one.

This callout contains a hidden section.

Source:

```md
<callout title="Exercise with optional help" tone="blue">
Sketch a non-convex function.

<hide>
Try a polynomial with more than one valley. <note>The valleys correspond to local minima.</note>
</hide>
</callout>
```

Result:

<callout title="Exercise with optional help" tone="blue">
Sketch a non-convex function.

<hide>
Try a polynomial with more than one valley. <note>The valleys correspond to local minima.</note>
</hide>
</callout>

A callout can contain another always-visible callout.

Source:

```md
<callout title="Outer exercise" tone="blue">
Find all local minima of your example function.

<callout title="Reminder" tone="purple">
A local minimum only compares nearby values.
</callout>
</callout>
```

Result:

<callout title="Outer exercise" tone="blue">
Find all local minima of your example function.

<callout title="Reminder" tone="purple">
A local minimum only compares nearby values.
</callout>
</callout>

A callout can also contain a collapsible callout.

Source:

```md
<callout title="Exercise with a nested hint" tone="blue">
Explain why your chosen point is a local minimum.

<callout title="Optional hint" tone="amber" collapse="closed">
State which neighbourhood you are comparing.
</callout>
</callout>
```

Result:

<callout title="Exercise with a nested hint" tone="blue">
Explain why your chosen point is a local minimum.

<callout title="Optional hint" tone="amber" collapse="closed">
State which neighbourhood you are comparing.
</callout>
</callout>

[^author-note]: This footnote uses standard Markdown footnote syntax.

#### Text
content::
\## Segments inside callouts

A callout can also wrap whole segments. Open it with `<callout title="Title">` on a line of its own (with `tone` and `collapse` as settings in the tag), put any segments inside, and close it with `</callout>`. Callouts nest to any depth. More live examples, including an article excerpt and a widget inside a box: [[../Lenses/Nested callouts demo]].

Source:

```md
<callout title="Quick check" tone="blue">

#### Text
content:: Answer before reading on.

#### Question: Open
id:: 3d0c2b7e-9f14-4a6b-8c5d-1e2f3a4b5c6d
content:: In one sentence: what distinguishes a local minimum from a global one?
optional:: true

</callout>
```

Result:

<callout title="Quick check" tone="blue">

#### Text
content:: Answer before reading on.

#### Question: Open
id:: 3d0c2b7e-9f14-4a6b-8c5d-1e2f3a4b5c6d
content:: In one sentence: what distinguishes a local minimum from a global one?
optional:: true

</callout>
{>>{"author":"Elias's AI","timestamp":1788012494825}@@Accept only after the platform PR "Allow segments inside callouts" is deployed; before that the platform renders this as broken text.<<}
