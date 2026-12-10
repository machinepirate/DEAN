## Week 1
* Brainstormed ideas surrounding a synth that puts emphasis on distortion and reverb
* Brainstormed various ideas for potential inspirations, most of which were later abandoned

## Week 2
* Started initial concepts based on PRIMADONNA, a previous project by Marce
* Started getting an idea of what parameters/effects will be applied
* Meeting to get set on the name for the project, the direction, and what kind of instrument will be shown

## Week 3
* Created distortion algorithm
* Created soft-clipping algorithm
* More planning into which parameters/effects will be applied

## Week 4
* Starting to figure out polyphony controls, and how they can be applied
* Initial concepts/sketches of UI, effects, parameters

## Week 5
* Started drafting UI models for DEAN, and got started using Figma's GUI Pro tool to build out the UI
* Drafted ideas for the UI and presentation for the plug-in
* Sketched out ideas for the mascot, a creature named Zephyr. Plans on how she will be integrated were still being decided

## Week 6
* Completed draft model of the UI for DEAN in Figma, ready for presentation with some basic animated elements
* Fixed issue with polyphony controls
* Had a meeting with course instructor, where we discussed the UI, steps to move forward, plans to integrate a unique reverse delay model
* Some work on optimization on a 13-voice model (admittedly earlier than needed, but may be helpful for further optimization)

## Week 7
* Additional research into controlling attack/release
* Various improvemenets to DEAN Demo
* Started work on the reverse delay (not implimented in WIP Demo)

## Week 8
* Work on reverse delay, multi-channel delay, pitched delay

## Week 9
* More work on building FX in gen
* Working on porting pitched/harmonic delay in gen~
* Working on trying to resolve RNBO issues
* Created Schroeder Reverb model

## Week 10
* RNBO Issue solved!
* Ported over new model of harmonic delay into gen~
* Completed stereo reverse delay and simple stereo delay
* Started porting over and building in RNBO
* Issues of sound not outputting at all from our gen~ patcher in RNBO

## Week 11
* Harmonic Delay worked and completed
* Finally got RNBO license to work on one of our computers
* RNBO trouble shooting
* Discovered major issue in regards to how RNBO processes the voices and ramp in gen~
* RNBO would abruptly mute voices before finishing their fall due to its automatic voice handling
* Attempting to find a new way to route voices

## Week 12
* Continued working on the reverse delay
* Attempting to find a new way to route voices
* Found a Cycling 74' package which has code that provides full ADSR envelope for notes
* replaced ramp with Cycling 74' asdr RNBO Synth Building Blocks patch
* Finally got a fully functional RNBO export running

## Week 13
* Finishing touches
* Finished up website and Post Mortem
