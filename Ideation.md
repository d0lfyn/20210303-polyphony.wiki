Ideation refers to the first stage of making music, where relationships of abstract space and time are musically notated. The ideas employed in Polyphony are _motifs_ made up of _notes_.

<img src="https://raw.githubusercontent.com/dolphinOfDelphi/20210303-polyphony/05a630c05c2d25fbdc601238e41ea8ae59b558c4/diagrams/20210305-diagrams-motif.svg" alt="A motif whose notes are [0, 3], [-1, 2], [1, 3]." width="500">

## Notes

Notes are musical atoms. They contain information on a relative spatial value in their displacement, and information on a relative temporal value in their span. Notes have no pitch equivalent until they are, taken as a motif, synthesised with a position. Their duration is determined when Sonic Pi interprets their span with a tempo.

A note can be transposed and inverted. Transposition adds a number of steps to the note's displacement. Inversion flips the sign of the note's displacement.

## Motifs

A motif is a sequence of notes. Motifs are taken as hypotheses during synthesis. Groups of notes have collective properties such as a peak and a trough. They also have a contour (the sequence of their features). Motifs can be put in retrograde, inverted, and transposed. Of note among transpositions is the zero transposition, where a group of notes is transposed so that the first encountered feature has a displacement of 0.
