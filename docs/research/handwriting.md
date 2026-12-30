# Handwriting from memory in Sanci

**Recommendation.** Use Hanzi Writer for guided practice. For recall and exams, collect the learner’s ink on a blank canvas and grade locally after submission. No remote handwriting provider is required for this approach.

## Why separate the modes?

- The [quiz API](https://hanziwriter.org/docs.html#quizzing) can hide the character and outline and disable hints and completion highlights. Yet the [quiz implementation](https://github.com/chanind/hanzi-writer/blob/master/src/Quiz.ts) renders each accepted reference stroke and gates progress on correctness. Even without hints this gives feedback during recall.
- The [matcher](https://github.com/chanind/hanzi-writer/blob/master/src/strokeMatches.ts) compares each drawn stroke to its expected position in the sequence using distance, endpoints, direction, shape and length. This tests a known target. It does not establish general legibility or a calibrated proficiency score.
- For blind recall, show only learner ink until submission. Compare stroke count and sequence per character, then apply a pinned adaptation of the matcher or a separately tested local comparator. Treat missing reference data as ungraded. Validate false passes and rejections with human-rated samples on phone and Mac, including swapped strokes, variants and partial words. No device trial was performed.

## Distribution checks

- Keep the [MIT code notice](https://github.com/chanind/hanzi-writer/blob/master/LICENSE) with copies or substantial portions, including an adapted matcher.
- [Reference data](https://github.com/chanind/hanzi-writer-data#license) comes from Make Me a Hanzi and Arphic fonts. Use a local charDataLoader with versioned assets for offline access. Check every simplified character against the selected HSK inventory before release.
- The [Arphic Public License, sections 1–2](https://github.com/chanind/hanzi-writer-data/blob/master/ARPHICPL.TXT) requires the unchanged license file with verbatim copies. Modifications require prominent dated change notices and availability under the same terms, with additional conditions for interactive use. Character removal and format conversion are named modifications. Review any subset or repackaging against those conditions before shipping. Keep data and code notices separate.
