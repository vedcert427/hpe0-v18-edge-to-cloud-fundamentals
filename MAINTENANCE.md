# Maintenance

This repository is tied to a specific exam guide revision. HPE revises exam guides and founded course outlines, so facts go stale. This file says what to re-check and when.

## Review routine

Check the sources in references/sources.md at least every three months, and immediately when any of these happen:

- HPE publishes a new revision of the HPE0-V18 exam preparation guide.
- The Rev. 26.21 course data sheet is replaced by a new revision.
- The HPE ATP - Edge-to-cloud architect certification page changes its requirements.
- A product named in the chapters is renamed, withdrawn, or moved to a new documentation page.

## What to re-check

1. Exam format: duration, question count, passing score, delivery language, and question types. Source 1.
2. The nine weighted objective areas and their percentages. Source 1.
3. The four ATP certification requirements and the recommended training course number and revision. Source 2.
4. Course duration, format, objectives, and the nine module outlines. Source 3.
5. Every vendor link in the Official vendor resources section. Confirm each URL still resolves and still points at the page its description claims. Sources 4 to 6.
6. Product names and generation references, for example iLO generations by ProLiant generation on the QuickSpecs page. Source 6.

## What to change when a source changes

- Update the affected chapter text, the objective weight table in chapter 00, and the site copy in docs/index.html together. Do not update one and leave the other stale.
- Update the version and access dates in references/sources.md.
- Remove any claim that the new source no longer supports. Do not keep a fact on the strength of an older snapshot.
- If a weight, format detail, or requirement cannot be confirmed from a current HPE source, remove it from the files and note the gap in the change description.

## Exam day facts this repository deliberately does not state

- Fees. Source 1 gives no price, so this repository gives none.
- Registration steps beyond what source 2 states about a Learner ID and a Pearson VUE profile.
- Any product specification, price, or configuration limit that is not on sources 3 to 6.

## Link health

Run a link check over README.md, content/, docs/index.html, and references/sources.md after each review, including the external practice link in the practice section of docs/index.html.
