# SLAY HACKS entry

## Title

Syllabus Splitter

## Tagline

Paste a syllabus, get a drill spec you can run. A model drafts the questions; without a key the tool says so and stops.

## The problem

Anyone building practice material starts from a syllabus and a blank page. Turning a syllabus into questions someone can actually drill takes hours, and the tools that claim to do it either need an account and a card, or invent questions that are subtly wrong and mark them confidently.

## What it does

You paste a syllabus. It splits it into sections from your own headings, then, if you give it a model key, drafts objectively markable questions against those sections. Every question is validated before it reaches you: the section must exist in the spec, the answer index must point at a real option, there must be at least two options. A reply that fails validation is rejected with the reason and you drop back to the offline split.

The output is a JSON spec, and a companion tool turns that spec into a single-file drill app.

## The AI, precisely

The model step is a plain chat completion with a strict output contract, called directly from the browser with the user's own key: OpenAI `gpt-4o-mini`, or Google `gemini-2.0-flash`. There is no server, so there is no key custody problem to get wrong: the key sits in the tab's session storage and goes only to the provider the user picked. Temperature 0.4, one call per split, and the JSON contract is enforced by the validator rather than trusted.

That design choice is the honest one for a tool like this: it never pretends to have AI when it has no key, and it never marks an answer it did not check.

## What is deliberately missing

A key. The tool asks for the user's own rather than shipping one in a public page, because a key in a public page is a key anyone can spend.

## Built with

Plain HTML, CSS and JavaScript in one file. No dependencies, no build step, no backend.

## Try it

Open `index.html`. Load the example, press Split with no key to see the offline split, then paste a key and press Split again to see questions drafted.

## Notes for judges

- The offline split is not a degraded mode bolted on; it is the default, and the interface says what the model adds.
- The validator is the part worth reading: it is what stops a plausible-but-wrong question reaching a learner.
