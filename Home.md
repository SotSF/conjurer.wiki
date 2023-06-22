# Stuff to do

## Bugs

- parameter values aren't saved if last variation is deleted
- doesn't transmit data in background because tick relies on requestAnimationFrame
- audio looping region selection creates large region sometimes

## Features

### Playground

- sliders should have editable min and max (currently clamped to 0-1)
- allow more than one effect
- (big) integrate variations to allow changing parameters over time automatically
- (big) implement layers and crossfading

### Variations

- implement [drag selection](https://github.com/daybrush/selecto/tree/master/packages/react-selecto)
- create a Random variation
- implement copying/pasting variations
- implement CanvasLiner (CanvasSpliner but with linear segments)
- allow recording a variation over time via some input (slider, knob)
- audio reactive variations (implement [this](https://github.com/califken/node-audio-peaks/blob/main/index.js) in a web worker?)

### Timeline

- implement 3+ layers

### Other

- implement sending different types of websocket events
- audio volume control
- some kind of global dimming solution
- set a max gl_PointSize based on canvas resolution
- simulate the infinity mirror

## Pattern/effect ideas

- pulse: allow editing the color of the wavefront
- pulse: provide colors via uniforms
- do something with a neon/bladerunner style color scheme