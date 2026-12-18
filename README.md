# Syllabus Splitter

Paste a syllabus, get a drill spec you can run.

Two states, and the tool is honest about which one you are in.

**No key.** It splits your syllabus into sections using your own headings and stops there. It does not draft questions, because inventing them without a model would be making things up. The output is still useful: a spec skeleton with the right section names, ready for you to fill in.

**With your key.** Paste your own OpenAI or Google Gemini key and it drafts objectively markable questions against those sections, then validates every one: the section must exist, the answer index must point at a real option, and there must be at least two options. A bad reply is rejected with the reason, and you fall back to the offline split rather than getting something wrong.

The key lives in the browser tab (session storage), is sent only to the provider you choose, and there is no server to send it to. There is no backend at all: one HTML file.

## Run it

    open index.html

No build step, no dependencies, no install.

## Output

A `spec.json` in exactly the shape Sprint Kit consumes:

    node sprintkit.mjs --spec spec.json --out app.html

Spec shape:

    {"title": string, "sections": [string], "minutes": number,
     "questions": [{"s": string, "q": string, "o": [string, string, string, string], "a": 0}]}

## Why it exists

The expensive part of a practice tool is the content, not the code. Sprint Kit makes the app free once the content is a spec. This makes the spec cheap to produce, and refuses to fake the part it cannot do without a model.

## Example

The bundled example is a synthetic syllabus for a fictional certificate in applied mycology. Nothing real, nothing private, nothing of anyone's study material.
