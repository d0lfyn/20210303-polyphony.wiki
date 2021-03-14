Ensembles are collections of instruments with which music is performed. Ensembles are mapped to MIDI ports with one channel per instrument. An ensemble may contain as many instruments as is desired. The program will automatically accommodate each instrument with its own voice.

## Instruments

In reality, music is performed on instruments that produce musical phenomena when played. Polyphony does not actually play any instruments or produce any sound on its own, but it does contain the functionality needed to send MIDI signals to endpoints which can interpret the signals and produce musical phenomena (primarily sounds). The transmission of musical signals is what is meant by "performance" in the context of this program.

To produce signals that can be properly interpreted and played back as intended, an abstraction is required on the side of the program to reflect on the playing techniques and limitations of the instruments at the endpoint. Each instrument in Polyphony is therefore a data structure containing the following information:

- short-length articulation keyswitches
- medium-length articulation keyswitches
- long-length articulation keyswitches
- legato articulation keyswitches
- continuous control numbers
- playing ranges

With these values, Polyphony is able to properly use an instrument at the endpoint.

## Use

To create instruments, it's easier to simply copy one of the existing instruments and use it as a template. The following arrays can be left empty:

- all articulations
- continuous control numbers

Only the playing range is required.

Once instruments have been defined, they can be put into ensembles for use. Again, it is easier to simply copy an existing ensemble and use it as a template. Any number of instruments can be put into an ensemble, and Polyphony will accommodate them with their own voices. Voices are mapped sequentially to MIDI channels on the ports defined, starting at channel 1 of the first port, and filling up to the last channel of the last port.
