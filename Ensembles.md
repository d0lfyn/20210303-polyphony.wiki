Ensembles are collections of instruments with which music is performed. Ensembles can be used to arrange Sonic Pi synths as well as MIDI instruments. An ensemble may contain as many instruments as is desired. The program automatically accommodates each instrument with its own voice.

## Instruments

Music is played on instruments. Polyphony plays music on Sonic Pi's built-in synths by default, but it can also send MIDI signals.

Abstractions are required on the side of the program to reflect on the playing techniques and limitations of each instrument. For instance, MIDI instruments are parametrised by a data structure containing the following information:

- short-length articulation keyswitches
- medium-length articulation keyswitches
- long-length articulation keyswitches
- legato articulation keyswitches
- continuous control numbers
- playing range

Sonic Pi synths on the other hand are parametrised by a data structure containing the following:

- synth
- playing range

With these data structures, Polyphony is able to properly use instruments.

## Use

To create instruments, it's easier to simply copy one of the existing instruments and use it as a template. The following arrays can be left empty:

- all MIDI articulations
- MIDI continuous control numbers

Only the Sonic Pi synth and playing range are required.

Once instruments have been defined, they can be put into ensembles for use. Again, it is easier to simply copy an existing ensemble and use it as a template. Any number of instruments can be put into an ensemble, and Polyphony will accommodate them with their own voices. Voices are mapped sequentially to MIDI channels on the ports defined, starting at channel 1 of the first port, and filling up to the last channel of the last port. Sonic Pi synths should be placed after MIDI instruments, so that channels align as expected.