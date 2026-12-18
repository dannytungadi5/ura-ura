# Ura-ura

A source-tracing demo for BASAibu Wiki proposals. **Live: [ura-ura.pages.dev](https://ura-ura.pages.dev/)**

Ura-ura takes one published proposal and shows where each claim in it comes from. The page opens on one sentence that exists in Indonesian and in Balinese, both printed in full, each with the figure it carries for the same result: the Indonesian sentence says `15,43%`, the Balinese sentence says `4.3`. Below that, nine claims are traced back to the seven sentences they came from, each with a label, a reason and a link to the published proposal. One card holds the disagreement between the two versions.

## What this is and is not

- **One proposal.** Everything here comes from [a single BASAibu Wiki proposal](https://basaibubali.org/WikithonResponse:A_Smoke-Free_Future_Starts_Today:_Strengthening_Education_and_Tobacco_Control_in_Indonesia). It is not a sample of the archive.
- **Hand-made.** The sentence split, the nine claims and every label were written by hand for this one proposal. No automated extraction runs on the page.
- **Not a pilot and not a service.** It is a demonstration of a method, not an organisation, a product or an offer. Nobody is running it for anyone.
- **Not a fact-check.** The page records what the proposal says and whether it names a source. It does not check the sources and does not decide which of the two figures is right.

## The labels

| Label | What it means |
| --- | --- |
| Cited in proposal | The proposal names a source. The source itself was not checked. |
| Interpretation | The passage reads or argues and reports no measurement, so there is no source to cite. |
| No citation | The text names no source for a factual claim. |
| Recommendation | A proposal for action, not a measured finding. |

## The drag comparison

The first screen holds two versions of one sentence in the same box: the Indonesian text underneath, the Balinese text over it, each covering the other. The vertical line between them is a slider, and it decides how much of each version you see.

- **Where it opens.** The line starts just past the longest Indonesian line, so the Indonesian sentence is readable in full on first load at every width and no word begins hidden. Drag it left to bring the Balinese version in.
- **No word is cut.** The cut follows the word boundaries of both versions line by line, so the line never slices through a word.
- **Keyboard.** The slider takes focus. Left/Right or Up/Down move it 2%, Home and End jump to either edge.
- **The figures below the box do not move with it.** `15,43%` is the Indonesian version's figure and `4.3` is the Balinese version's; the box under the sentence says which is which, whichever way the line is dragged.
- **Narrow screens.** Below 640 px the two versions stack, one above the other, and the line is hidden. Nothing is cut, and both versions read in full.

## Nine claims from seven sentences

The Indonesian text of the proposal is nine sentences. Seven of them carry a claim; two of those seven carry two claims each. That is how nine claims come from seven sentences. The two sentences that carry no claim are the opening statement of the problem and the bridge sentence that introduces the studies.

| Sentence | Opens with | Claims |
| --- | --- | --- |
| 1 | Tingginya jumlah perokok di Indonesia… | none — states the problem in general terms |
| 2 | Berdasarkan Survei Kesehatan Indonesia (SKI) 2023… | 1, 2 |
| 3 | Angka tersebut menunjukkan bahwa… | 3 |
| 4 | Kondisi ini tentu tidak hanya mengancam… | 4 |
| 5 | Sebagai respons terhadap kondisi tersebut… | 5 |
| 6 | Namun, efektivitas kebijakan tersebut… | 6 |
| 7 | Di sisi lain, berbagai penelitian menunjukkan… | none — introduces the studies that follow |
| 8 | Media infografik mengenai bahaya nikotin… | 7, 8 |
| 9 | Oleh karena itu, upaya menekan angka perokok remaja… | 9 |

The claim cards number the seven sentences they use, in order: sentence 1 of 7 is the SKI sentence, and sentence 7 of 7 is the closing recommendation. Every card links back to the published proposal the sentence came from.

## Method

1. **Read the proposal.** Both versions of the sentence are kept verbatim, punctuation included. The Balinese version has no percent sign on either figure; the page does not add one.
2. **Split into claims.** Each claim is a phrase that could be checked on its own.
3. **Compare claims.** Claims that agree are grouped, conflicting claims are flagged, and gaps are listed as open questions rather than filled in.

The archive-wide comparison drawn in the method section is proposed work. It has not been run.

## Archive counts

Counts describe BASAibu Wiki Bali only, checked on 18 December 2026 (UTC+8).

| Count | What was counted |
| ---: | --- |
| 3,884 | Non-redirect pages in the `WikithonResponse` namespace (5552), counted by paging the `allpages` API with `aplimit=500` across eight responses. |
| 8 | Parent Wikithon cycle pages in `Category:Wikithon`. |
| 3 | Instruction languages published: Balinese, Indonesian and English. |
| 5 | Distinct policy brief topics, after excluding the test page and merging one duplicate topic, among six PDF entries in `Category:PolicyPaper`. |

## Limits

- One proposal, one sentence pair, nine claims. Nothing here generalises to the rest of the archive.
- "Cited in proposal" means a source is named, not that it was opened. No source was checked.
- The two figures conflict and this page does not resolve them. It shows both, in place, and says so.
- The Balinese text is reproduced as published, including its missing percent signs and its missing closing full stop.
- The page is static HTML, CSS and JavaScript with no build step, no analytics and no requests to third parties.
- The drag comparison needs a pointer or a keyboard and works from 640 px wide; below that the two versions stack and the handle is hidden. See "The drag comparison" above for how it opens and how the cut follows words.

## Files

- `index.html` — the whole demo, including its styles and script.
- `404.html`, `mark.svg`, `og.png` — not-found page, wordmark and social card.

## Licence

MIT. See [LICENSE](LICENSE).
