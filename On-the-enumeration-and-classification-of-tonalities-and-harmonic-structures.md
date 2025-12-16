

As there are twelve distinct musical notes in an octave under equal
temperament, a 12-bit integer can be used to count through all 4096
possible combinations.

Basically the corresponding number can be used to represent any tonality,
that is the set of musical notes used within a composition or part thereof.
However, as for a useful representation of the underlying harmony, this
would be too mathematical and rather clumsy, because we are then counting
many combinations that are trivial (not very interesting
in the first place) or fall short on being more interesting than previously
counted ones, just being transposed (bitwise rotated) copies or logical
inverses of the respective same structure.
Also, this representation doesn't provide further information about the
represented tonality. For example, looking at the 2741 (C-major) and 1717
(G-major) it is not apparent that we're looking at the same structure,
just transposed differently.

For a canonical representation of harmonic structure, that is one that
is invariant under chromatic transposition, let's exclude any combination
of bits that happens to be a rotated version of one seen before. We can
easily accomplish this by unsigned integer comparison and picking the
lowest value. A representation in binary provides a visualization where a
reverse notation, analog to the order of notes on a piano keyboard is most
intuitive.
Chromatic transposition can then be represented by a separate number.

Together the two aforementioned values can already uniquely indentify any
selection of the musical octave's twelve notes, however, can we do better?

We haven't dealt with logical inverses. Combinatorically, there aren't any
much interesting structures with more than six notes, as we can get those
by swapping ones and zeros. The natural tonality (as e.g. reflected by the
white piano keys, also often ambiguously called "major scale") does not add
anything new to the structure of the pentatonic (as reflected by the black
piano keys), as one is simply what's not part of the other. So let's again
only count the respective simpler structures (the pentatonic in the example)
and mark whether to invert it or not. Most musical insights apply to either
and can be shared.

As for classification, above discussion should make it obvious that the
number of notes is very useful for grouping. Then there's obviously minimum
and maximum distances between notes (as e.g. 2-3 for black and 1-2 for white
piano keys) and their minimum and maximum adjacency (e.g. 1-2 for white and
1 for black keys).

An interesting observation is that the maximum number of possible unique
transpositions can depend on the structure due to symmetry. In an extreme
case, every second bit is set and we can only rotate once before repeating,
that would be the case representing the whole tone scale. As for another
example, the augmented major chord can only be placed at four adjacent
semitones before reaching the inversions of these placements. The maximum
shift value can be used for classification.
A different way to represent this property, more tailored towards scales in
music, can be to count the number of distinc modes, that is the number of
steps _within the scale_ before patterns start repeating.

It is important to notice, that the structure of the natural tonality, and
the pentatonic as its logical inverse, has a unique combinatorical property
in that it can be moved in its entirety by moving certain single notes to a
respective neighboring semitone (apart from the trivial singular edge case
of a single note structure and its logical inverse). These certain notes are
where you place the sharps and flats to denote the key in score notation, or
more practically put; the alterations that occur when walking the circle of
fifths.

The number of notes to move for a transpose of the entire tonality by a fifth
is the number of consecutive notes on the circle of fifths. In the generalized
case to be moved by distances other than a semitone (the semitone distance in
the special cases of the natural pentatonic and heptatonic scales comes from
stepping five or seven fifths respectively).

The number of consecutive groups tells us how many notes we have to move for
a transposition by a fifth. In the app I denote these with capital letters,
where A means that all notes are adjacent stepping in fifths.

Structures that jump by intervals other than fifths when moving indiviual
notes could be an interesting field for future research. I speculate that
these could prove musically useful too.
