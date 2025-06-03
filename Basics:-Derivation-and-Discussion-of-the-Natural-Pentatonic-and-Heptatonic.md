As previously discussed, stepping in fifths lets us derive the musical notes.
Five notes derived from four of such steps resemble the Natural Pentatonic
tonality, while the first note is the root of its major mode. So starting at
C we get C, G, D, A, E, depicted in green in the figures.
Ordering by pitch we can derive C-Major-Pentatonic as: C, D, E, G, A.
Because of Equal Temperament, we can derive a similar scale starting at any
note and it sounds the same just higher or lower, in other words; only its
absolute pitch differs - in contrast to historic musical instruments before
Equal Temperament was being used which had to be tuned to a specific key.

More interestingly, the symmetry we get from Equal Temperament lets us change
keys rapidly within a piece of music. It has been used extensively throughout
many different styles of music, and even defines some of those, such as for
example traditionally Blues and Jazz. This so called Modal Mixture is loads
of fun in improvisational music and a celebrated key ingredient to freer
forms of music, such as modern Jazz and Jazz-inspired fusion, which in turn
nowadays influence artists serving the entire range of musical genres from
contemporary to popular.

Further, the Natural Tonality (as e.g. reflected by the piano keyboard) has
beautiful, combinatorically fractal traits. Throughout the history of music,
musicians have exploited these, some more and others less consciously, but as
for an exhaustive, scientific discussion, clearly deserve close examination:

Extending above derivation of the Natural Pentatonic on both ends - with one
fifth below and another above yields the Natural Heptatonic. In above example
the respective notes are F and B, our tonality spans all the white keys, and
(keeping the C we started at as the tonal center) is commonly called C-Major.

At the opposite end of the circle of fifths are all the remaining notes, the
ones not in part of the Natural Heptatonic we derived, and following from the
symmetry, resemble another Natural Pentatonic, which in case of our example
are all the black keys on the piano keyboard, depicted in blue in the figures. 
The major mode of their Pentatonic tonality is rooted at G♭/F♯.

Since the Natural Heptatonic consists of seven consecutive fifths, this means
three subsets of five consecutive notes each, in other words; overlapping
Natural Pentatonic structures! In case of the example, the respective major
modes are at F, depicted in yellow, C, depicted in green, and G, depicted in
red in the figures. As we extended C-Major-Pentatonic with two notes on both
ends, F-Major-Pentatonic added the F- and G-Major-Pentatonic added the B.

Below figure shows the Natural Pentatonic structures of the piano keyboard on
the Circle of Fifths. It also shows the musical intervals relative to C, but
because of aforementioned symmetry, this depiction could be based starting with
any other note - the structure is invariant under transposition:

![Circle of Fifths](https://github.com/user-attachments/assets/78433569-6f40-42c6-b4d0-78ddbb909f0e)

Another observation is that C-Major(-Heptatonic, and also C-Major-Pentatonic
as a subset thereof) is completely defined by F- and G-Major-Pentatonic, the
predecessor and successor of C-Major-Pentatonic. Following from the symmetry
of the circle of fifths, any Natural Heptatonic can be seen as the overlap of
the predecessor and successor of its corresponding Natural Pentatonic.

In practice, because musical notes repeat in octaves, two consecutive fifths
sum up to a major second, or, by another name; a whole tone step. So the two
overlapping Natural Pentatonic tonalities that define the Natural Heptatonic
are just two semitones apart! Since the Natural Pentatonic does not contain
any semitone steps, all notes not in the Natural Heptatonic - the Pentatonic
inverse represented by the black keys in case of C-Major - must lie in their
middle! These three Natural Pentatonic structures have a respective distance
of 5-7 semitones from the one that corresponds to the Heptatonic; a fifth
down, 5 semitones, same as a fourth up, a tritone, 6 semitones, a fancy name
for a flat or diminished fifth or sharp or augmented fourth, and a fifth up,
7 semitones (which also, as just to mention it for the sake of completeness,
symmetrically is the same as a fourth down - a fourth and a fifth sum up to
an octave, the tritone in their middle, but at the complete opposite side of
the circle of fifths). These distances are depicted by the yellow, blue and
red arrows in above figure.

The following figure shows how the piano keyboard reflects these Natural
Pentatonic structures and how the note of C-Major, reflected by the white keys,
exemplary for the Natural Heptatonic, can be either be found in
F-Major-Pentatonic, the previous, or in G-Major-Pentatonic, the next pentatonic
structure, respectively shown in yellow and red, or in both of them.
C-Major-Pentatonic is shown in green all notes _not_ in C-Major(-Heptatonic),
that is F♯ or G♭-Major-Pentatonic, reflected by the black keys, in blue:

![Piano Keys Pentatonics](https://github.com/user-attachments/assets/404ae9f0-26a9-4366-9ffc-c726066beed3)

As discussed so far, the Natural Pentatonic fits with all its notes into the
Natural Heptatonic at three different positions. Again, because musical notes
repeat in octaves, additional notes end up in the gaps resulting from the
overlap. These superpentatonic structures are self-similar, as they are all
supersets of the Natural Pentatonic, but are not identical, for the additioal
notes turn them into degrees of the Heptatonic depending on their positions.
Taking a closer look at these differences and their impact on the inverse
brings us to the combinatorically unique property of the Natural Pentatonic
and Heptatonic tonalities: they can be tranposed in their entirety by moving
certain individual notes just by a semitone.

That in itself is of course no secret, as it is fundamental to score notation,
however, the fact that it is indeed the only out of all 4096 possible tonality
subsets of the twelve notes with this trait (ignoring the trivial singular edge
cases of one single note and, inverse to that, eleven note structures) may come
as a surprise.
It can be proven with a computer program implementing an exhaustive search, or
constructively, reasoning that by pidgeonhole principle, the structure of the
black keys could not look any different within a system of twelve notes.

The following figures illustrate this process; understanding the black keys as
a visualization of the gaps in C-Major, let's play an F♯ instead of F, and as
a thought experiment, create a keyboad where all the keys we play are white.
Now it becomes obvious that the root of the Major mode, previously C has
shifted and become G. We can play that on repeat, rise C to C♯ and end up with
D-Major, and so on - this way walking clockwise around the Circle of Fifths:

![Piano Keys CoF Walk CW](https://github.com/user-attachments/assets/bd6bda11-9f2e-410c-a1c7-18616205624d)

Similarly we can walk counter-clockwise, lowering the B to B♭ going to F-Major,
lowering E to E♭ to B♭-Major, and so on:

![Piano Keys CoF Walk CCW](https://github.com/user-attachments/assets/a506d2ac-30f8-4025-a72b-057bd60101ea)

