# Stuff to do

## Bugs

- when two layers are active and the first layer has effects, only shows first layer WITHOUT effects
- jitter when introducing new layer: one frame is drawn with old parameters probably

## Features

- having to extend variations: be able to include a flat variation up to a point
- playground: editable min and max
- implement 3+ layers
- implement copying/pasting variations
- implement CanvasLiner (CanvasSpliner but with linear segments)
- allow recording a variation over time via some input (slider, knob)
- audio reactive variations
- audio volume control
- some kind of global dimming solution
- set a max gl_PointSize based on canvas resolution
- simulate the infinity mirror
- make [some of these easing functions](https://easings.net/) into parameter variations

## Pattern/effect ideas

- effect: 2d simplex noise/cloud mask
- effect: make grayscale/black+white
- effect: tiling, like shaper, manipulates image rather than just masking
- pulse pattern: vary the phase over y for spiralling effect
