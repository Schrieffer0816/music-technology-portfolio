# Schrieffer's Music Technology Portfolio

These two Python projects explore different ways of combining music and programming: creating walking bass lines and finding related musical passages across performances.

## Explainable Walking Bass Generator

How can a program create a bass line that follows a chord progression while making its note choices easier to understand?

This project generates walking bass lines with four quarter notes per 4/4 bar. It compares random note selection, probabilities derived from FiloBass examples, and musical rules for beat position, voice leading, and approaching the next chord.

The local web interface plays the generated bass line, explains note choices, and exports MIDI. A fixed-seed comparison uses measures such as average pitch movement and repeated notes; these measures do not fully describe musical quality.

The current design uses one chord per bar and a fixed rhythm.

[View the project and source code](https://github.com/Schrieffer0816/explainable-walking-bass-generator)

## Cross-Instrument Music Fingerprint Retrieval

Can a computer find a musical passage when the query and reference are different performances, possibly played on different instruments?

This project uses CQT-based Chroma features and their changes over time (Delta Chroma) to compare recordings. Subsequence dynamic time warping searches full reference recordings for matching intervals, allowing for differences in performance speed.

The local demo accepts audio and video, displays the five closest references, and lets users listen to the query and matched excerpts. Its library contains 304 MusicNet recordings and a piano recording of Pachelbel's Canon; a guitar performance can be used as a query.

Validation and independent tests support piano matching more strongly than cross-instrument matching. A low distance is a possible match, not proof that two recordings are the same work.

[View the project and source code](https://github.com/Schrieffer0816/music-fingerprint-retrieval)

## Running the projects

Each repository provides setup instructions and details about its data. The music retrieval demo requires reference audio and precomputed features to be prepared separately.
