Polyphony is a program that makes polyphonic music. It does this in three stages: ideation, composition, and performance. Each stage has dedicated settings and functions.

## Threads

The following are the major named threads that operate when the program is running:

live loop       | description
---             | ---
maintainLog     | Performs logging operations every measure.
maintainSpace   | Coordinates spatial state, including chord progressions and key modulations.
measureTime     | Keeps calculations and events in time.
maintainVoices  | Coordinates voices and their operations from ideation through to composition and finally performance.

The relationship of these live loops can be seen in the following diagram:

<img src="https://raw.githubusercontent.com/dolphinOfDelphi/20210303-polyphony/05a630c05c2d25fbdc601238e41ea8ae59b558c4/diagrams/20210305-diagrams-named-threads.svg" alt="Diagram of major threads in Polyphony." width="500">

Arrows point from parent threads to child threads unless indicated otherwise. Dotted arrows point from threads to threads to which they are synced. In this case, these dotted arrows show which threads depend on time.

The diagram includes a number of the major named threads in the program. Each voice has a dedicated thread generated for it once it has been prepared for performance. Each thread survives for the duration that its voice is active.
