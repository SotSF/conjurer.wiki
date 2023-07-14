# Stuff to do

## Bugs

- loading conjurer in vertical mode leaves screen in wonky state
- voice clicking to select some variations also clones them

## Features

- "new experience" menu item: create a blank experience with name "untitled"
- share button: create a link that anyone can visit to view a experience in a clean (non-edit) way

### Playground

- editable palette parameters
- come up with palette presets
- sliders should have editable min and max (currently clamped to 0-1)
- (big) integrate variations to allow changing parameters over time automatically
- (big) implement layers and crossfading
- share button: share a link of pattern+effect(s)

### Variations

- implement [drag selection](https://github.com/daybrush/selecto/tree/master/packages/react-selecto)
- create a Random variation
- implement copying/pasting variations
- implement CanvasLiner (CanvasSpliner but with linear segments)
- allow recording a variation over time via some input (slider, knob)
- audio reactive variations (implement [this](https://github.com/califken/node-audio-peaks/blob/main/index.js) in a web worker?)

### Timeline

- markers: time, name, color, notes
- implement 3+ layers

### Other

- implement sending different types of websocket events
- audio volume control
- simulate the infinity mirror

## Pattern/effect ideas

- do something with a neon/bladerunner style color scheme
- add a color palette to construct