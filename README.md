# Text Complexity Checker

![Text Complexity Checker interface](assets/text-complexity-checker.jpg)

A local, single-file prototype for examining how the packaging of a text may create avoidable reading friction. Paste text to see readability estimates, sentence-level hotspots, structure signals, language flags, and concrete places to review first.

Everything runs in the browser. There are no dependencies, accounts, model calls, analytics, or network requests, and pasted text is not transmitted anywhere.

## Why I built it

My writing often has to move between very different contexts: scholarly preprints, educational material, public explainers, and short social-media posts. Complexity can be appropriate, but unnecessary sentence structure, abstraction, or weak organization can make the underlying idea harder to reach.

I built this checker as a fast way to compare a draft with its intended context and identify passages worth another look. It is also an early experiment in a broader interest of mine: tools that help preserve meaning while adapting how an idea is presented to different audiences.

— Andrew Waller-DeLaRosa

## Try it

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Paste text or load the included sample.
4. Choose the closest target context.
5. Review the score components, highlighted sentences, and recommendations.

Click a highlighted sentence for an explanation and a focused editing prompt. You can label flags as **Useful**, **Intentional density**, or **Noise / false positive**, then copy or download a Markdown report.

## What it examines

- Six familiar readability measures: Flesch Reading Ease, Flesch-Kincaid, Gunning Fog, SMOG, Coleman-Liau, and Automated Readability Index.
- Sentence-level signals including length, clause stacking, nested punctuation, nominalizations, passive constructions, and vague pronouns.
- Structural signals including paragraph length, signposting, parenthetical density, and abstract language without a nearby example.
- Configurable target profiles for a general audience, accessible handouts, web copy, essays or blogs, and technical or academic writing.
- Public-domain reference excerpts scored by the same engine, providing rough comparison points rather than an external calibration standard.

The 0–100 result combines four visible heuristic components. It is intended to organize attention, not to provide an authoritative grade for the text or its author.

## Status and limitations

This is an experimental prototype. Its output is directional and should not be treated as a validated measure of cognitive load, accessibility, comprehension, audience fit, or writing quality.

Readability formulas reduce language to countable features and can miss context, prior knowledge, purpose, layout, motivation, and intentional stylistic complexity. Syllable counts are approximated in JavaScript rather than looked up in a pronunciation dictionary. The language flags are likewise prompts for human judgment, not universal writing rules.

An internal evaluation is in progress across five non-sensitive writing contexts. Reviewers classify the strongest flags as useful, intentionally dense, or noise. No completed evaluation result or scientific validation is claimed in this release.

## Related direction

This repository stays focused on one job: identifying possible friction in an existing text. Audience adaptation—changing context, examples, pacing, vocabulary, or next actions for a particular reader—is related, but remains a separate design problem rather than another score inside this tool.

## Reference excerpts

The embedded comparison excerpts come from works identified by Project Gutenberg as public domain in the United States:

- [The Tale of Peter Rabbit](https://www.gutenberg.org/ebooks/14838) — Beatrix Potter
- [Aesop's Fables](https://www.gutenberg.org/ebooks/21) — translated by George Fyler Townsend
- [The Adventures of Tom Sawyer](https://www.gutenberg.org/ebooks/74) — Mark Twain
- [Pride and Prejudice](https://www.gutenberg.org/ebooks/1342) — Jane Austen
- [A Tale of Two Cities](https://www.gutenberg.org/ebooks/98) — Charles Dickens
- [The Declaration of Independence](https://www.gutenberg.org/ebooks/1)
- [The Critique of Pure Reason](https://www.gutenberg.org/ebooks/4280) — Immanuel Kant, translated by J. M. D. Meiklejohn

Public-domain status varies by country. Check the law that applies where you are using or redistributing the excerpts. These excerpts are not claimed as original project code and are not covered by the author's copyright notice in the MIT License.

## Feedback

Unexpected scores and examples of useful, intentionally dense, or noisy flags are especially helpful. GitHub Issues are welcome, although this experimental repository does not promise active support or a development schedule.

## License

The original project code and documentation are available under the [MIT License](LICENSE). See the reference-excerpt note above for the embedded public-domain text.
