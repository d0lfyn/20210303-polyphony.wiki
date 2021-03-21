In Polyphony, performance refers to the final stage of making music, during which musical syntheses are translated into musical events by voices. Among the events that this program can output are MIDI signals, which can be interpreted by a suitable endpoint.

A variety of modes of performance exist, which operate under different settings. Currently, these modes are: articulated and sustained. Different voices exist for each.

In parallel with the transmission of MIDI signals for pitches is the transmission of MIDI signals for MIDI CC changes. The MIDI CC functionality is calculated using trigonometric functions for smoothness, and helps make otherwise static MIDI signals more interesting.

## Voices

Voices are an abstraction of musical agents. Each instrument in the ensemble set for a performance mode is mapped to a voice, which performs on either a Sonic Pi synth or a MIDI channel. Voices are prepared with musical material (i.e. a synthesis), generated (i.e. allocated a thread) if said material is available, and finally perform when their time arrives.

## Articulated Voices

Articulated voices use the short-duration, mid-duration, and legato keyswitches of an instrument. They perform relatively fast-changing passages, in line with the musical material that is assigned to them.

Articulated passages are not pre-determined. Rather, on the spot of performance, the musical material (i.e. the synthesis) is interpreted so as to present one idea (or hypothesis) at a time, rhythmically. The interpreted hypothesis is repeated until either a space change and recomposition forces a change, or until a randomly determined point. Thence, concluding material is presented, after which either a new rhythmic hypothesis interpretation is set up to continue the performance, or the voice finishes, playing another measure of concluding material.

## Sustained Voices

Sustained voices use the long-duration keyswitches of an instrument. They perform slow and unchanging lines, and are assigned a special motif called an _infinitum motif_, which contains a nil span and a displacement of zero. The infinitum synthesis is used during calculations of space relationships.
