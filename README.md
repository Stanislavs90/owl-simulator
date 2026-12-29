# Owl simulator

A 3D owl game that runs in the browser, built with [three.js](https://threejs.org). Pick one of six owls, name it, and hunt a moonlit farm valley from dusk to dawn.

**Play:** https://owl-simulator.stanislavlabs.com

## The owls

Barn owl, great horned owl, snowy owl, great gray owl, screech owl and barred owl. Each has its own plumage, face, call, speed, turning circle, hearing and flap noise.

## Things to do

- Listen for voles in the grass, glide in quietly and strike
- Carry them to the barn loft and raise three owlets until they fledge
- Turn your head 270 degrees
- Call, and get an answer from the owl in the old oak
- Cough up a pellet
- Fly right through the barn, skim the pond, and sit on the scarecrow and the weathervane

A night lasts about nine minutes.

## Controls

| Key | Action |
|---|---|
| Space | Take off, flap |
| W / S or up / down | Climb / dive |
| A / D or left / right | Turn (turns your head on a perch) |
| E | Strike |
| F | Perch, take off, feed the owlets |
| Q | Listen |
| H | Call |
| G | Eat |
| P | Cough up a pellet |
| B | Bob your head |
| I | Invert up and down |
| M | Sound on or off |
| Drag / scroll | Look around / zoom |

Phones and tablets get a joystick and buttons. The Invert button swaps up and down for the stick and the keys.

## How it works

Everything is in `index.html`, with no build step and no image or sound files.

- **Feathers:** well over a thousand instanced feathers per owl, with bars, streaks, spots and pale edges drawn in the shader from each species' colours.
- **Wings:** three bones a side with separate primaries, secondaries and coverts, so the wings fold, flap, twist and bend.
- **Flight:** speed trades with height, and flapping buys both back at the cost of stamina and noise.
- **Voles:** they forage, freeze and bolt depending on how loud you are and how close.
- **Grass:** tens of thousands of blades placed on the GPU around the player, which part under low wings.
- **Sound:** calls, rustles and wind are synthesised with the Web Audio API and placed in 3D.

three.js 0.170.0 loads from the jsDelivr CDN, so the game needs an internet connection. Progress is saved in the browser.

## Run it locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.
