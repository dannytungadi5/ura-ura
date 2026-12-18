# Ura-ura

A source-tracing demo for BASAibu Wiki proposals. **Live: [ura-ura.pages.dev](https://ura-ura.pages.dev/)**

Ura-ura takes published proposals and shows where each claim in them comes from. It holds two: one from the Bali wiki, in Indonesian and Balinese, and one from the South Sulawesi wiki, in Makassarese and Buginese.

On the first, the page opens on one sentence that exists in Indonesian and in Balinese, each with the figure it carries for the same result: the Indonesian sentence says `15,43%`, the Balinese sentence says `4.3`. Both sentences are printed in full in the disagreement card; the comparison at the top shows only the closing line of each. Below that, nine claims are traced back to the seven sentences they came from, each with a label, a reason and a link to the published proposal. One card holds the disagreement between the two versions.

The second proposal, further down the page, is quoted in its Makassarese and Buginese versions, and its six claims are traced back to their sentences the same way. Its two local-language versions agree with each other and neither gives a figure, so it has no disagreement card; what it does show is a claim that neither version sources.

## What this is and is not

- **Two proposals, not a sample.** The first comes from [a BASAibu Wiki Bali proposal](https://basaibubali.org/WikithonResponse:A_Smoke-Free_Future_Starts_Today:_Strengthening_Education_and_Tobacco_Control_in_Indonesia), the second from [a BASAibu Wiki Sulsel proposal](https://basaibusulsel.org/WikithonResponse:A_Tranquil_Oasis_in_the_Heart_of_the_City:_The_Secret_of_the_Mindful_Village). They are not a sample of the archive.
- **Hand-made.** The sentence split, the fifteen claims and every label were written by hand for these two proposals. No automated extraction runs on the page.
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

- **Where it opens.** The line starts just past the longest Indonesian line, so the Indonesian text in the box is readable in full on first load at every width and no word begins hidden. The box holds the closing clause of the sentence; both sentences are printed whole in the disagreement card. Drag the line left to bring the Balinese version in.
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

Claim numbers run from 1 to 15 across the page: 1 to 9 for this proposal, 10 to 15 for the second one. A claim number points at one claim only, so the register can name one without saying which proposal it belongs to.

## The second proposal, in Makassarese and Buginese

[A Tranquil Oasis in the Heart of the City: The Secret of the Mindful Village](https://basaibusulsel.org/WikithonResponse:A_Tranquil_Oasis_in_the_Heart_of_the_City:_The_Secret_of_the_Mindful_Village) was published on BASAibu Wiki Sulsel for the mental-health Wikithon, in four versions: Makassarese, Buginese, Indonesian and English. The page quotes the two local-language versions of one sentence side by side, with the vague part marked in both, and then six claims from the Makassarese text, each with the sentence it came from, a label and a reason.

- **No disagreement card.** Neither local-language version gives a figure, so there is nothing for the two versions to disagree about. The page says that rather than inventing a difference.
- **No cited claim.** The proposal names no source anywhere in its text, so none of its claims carries the "Cited in proposal" label. The page states this as a finding about the proposal.
- **Same method.** The claims are split the same way as the first proposal's: each is a phrase that could be checked on its own, tied to the sentence it came from.

## Method

1. **Read the proposal.** Both versions of the sentence are kept as they are written, punctuation included. The published page renders the Balinese sentence without a percent sign on either figure, so the quote follows that render; the proposal's stored text carries the signs, and the page does not add or remove them.
2. **Split into claims.** Each claim is a phrase that could be checked on its own.
3. **Compare claims.** Claims that agree are grouped, conflicting claims are flagged, and gaps are listed as open questions rather than filled in.

The archive-wide comparison drawn in the method section is proposed work. It has not been run.

## Archive counts

Counts for the four BASAibu wikis, checked on 18 December 2026 (UTC+8). They move as entries are added.

| Count | What was counted |
| ---: | --- |
| 12,454 | Pages in `Category:WikithonResponse`: Bali 3,879, South Sulawesi 3,446, South and East Kalimantan 3,400, West Nusa Tenggara 1,729. These are pages, not distinct proposals: a proposal can have a page per language version, and each page is counted. The Java wiki on basaibu.org is not counted. |
| 20 | Policy briefs published across the four wikis in `Category:PolicyPaper`, after leaving out three test pages, one sample page and one duplicate topic. |
| 5 | Local languages the wikis publish in: Balinese, Makassarese and Buginese, Banjarese, Sasak. Indonesian and English run alongside them. |
| 2021 | The year Wikithons started in Bali, then in South Sulawesi, per BASAibu's endline study. For South and East Kalimantan and West Nusa Tenggara, basaibu.org gives 2024 as when that work began (a collaboration in Kalimantan, a replication project in NTB), which is not a wiki launch date or a first Wikithon. |

Sources: [Category:WikithonResponse](https://basaibubali.org/Category:WikithonResponse) and [Category:PolicyPaper](https://basaibubali.org/Category:PolicyPaper) on each of the four wikis ([Bali](https://basaibubali.org/), [South Sulawesi](https://basaibusulsel.org/), [South and East Kalimantan](https://basaibukalimantan.org/), [West Nusa Tenggara](https://basaibuntb.org/)); the languages from [basaibu.org](https://basaibu.org/); the 2021 start from [the programme's endline study](https://basaibu.org/wp-content/uploads/2024/10/FINAL-ENDLINE-REPORT-SMERU-ENGLISH.pdf).

## Limits

- Two proposals, two sentence pairs, fifteen claims. Nothing here generalises to the rest of the archive.
- "Cited in proposal" means a source is named, not that it was opened. No source was checked.
- The two figures conflict and this page does not resolve them. It shows both, in place, and says so.
- The Balinese text is reproduced as the published page renders it, without the percent signs and the closing full stop that render drops. The proposal's stored text carries the percent signs.
- The page is static HTML, CSS and JavaScript with no build step, no analytics and no requests to third parties.
- The drag comparison needs a pointer or a keyboard and works from 640 px wide; below that the two versions stack and the handle is hidden. See "The drag comparison" above for how it opens and how the cut follows words.

## Files

- `index.html` — the whole demo, including its styles and script.
- `404.html`, `mark.svg`, `og.png` — not-found page, wordmark and social card.
- `CHANGELOG.md` — what each release changed.

## Licence

MIT. See [LICENSE](LICENSE).
