# Stuff to do

## Pre-playa

- try to minimize draw calls
- maybe remove opacity layer stuff?
- look into reuse of threejs fiber components rather than destroying/recreating. Maybe use [layers](https://threejs.org/docs/#api/en/core/Layers)
- camera frustum: make as small as possible
- controller: format for mobile
- performance mode: lock zoom, maybe don't render anything inside of blocks?
- audio latency slider
- playground: implement checkbox for parameters with step 1, 0 to 1

## Bugs

-

## Features

- playlist: persist
- share button: create a link that anyone can visit to view a experience in a clean (non-edit) way

### Playground

- come up with palette presets (neon/bladerunner)
- (big) integrate variations to allow changing parameters over time automatically
- (big) implement layers and crossfading
- share button: share a link of pattern+effect(s)

### Variations

- implement [drag selection](https://github.com/daybrush/selecto/tree/master/packages/react-selecto)
- create a Random variation
- implement CanvasLiner (CanvasSpliner but with linear segments)
- allow recording a variation over time via some input (slider, knob)

### Timeline

- implement 3+ layers
- minimap

### Other

- implement sending different types of websocket events
- simulate the infinity mirror
- beatmatching/tooling to line up blocks+variations to the beats of a song

## Pattern/effect ideas

- add a color palette to construct
