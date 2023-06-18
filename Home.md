# Stuff to do

## Bugs

- doesn't transmit data in background because tick relies on requestAnimationFrame
- audio looping region selection creates large region sometimes

## Features

### Playground

- sliders should have editable min and max (currently clamped to 0-1)
- allow editing parameters for effects
- implement cartesian view
- (big) integrate variations to allow changing parameters over time automatically
- (big) implement layers and crossfading

### Variations

- create a Random variation
- having to extend variations: be able to include a flat variation up to a point
- implement copying/pasting variations
- implement CanvasLiner (CanvasSpliner but with linear segments)
- allow recording a variation over time via some input (slider, knob)
- audio reactive variations
- make [some of these easing functions](https://easings.net/) into variations

### Timeline

- implement 3+ layers

### Other

- audio loading spinner
- audio volume control
- some kind of global dimming solution
- set a max gl_PointSize based on canvas resolution
- simulate the infinity mirror

## Pattern/effect ideas

- pulse: allow editing the color of the wavefront
- pulse: provide colors via uniforms
- do something with a neon/bladerunner style color scheme
- play with smoothly interpolating cartesian->polar and vice versa