# FACE DANCE REVOLUTION 😮😲😙🤨

**[PLAY NOW](https://ashleywolf.github.io/face-dance-revolution/)** (your coworkers will have questions)

DDR, but the arrows are facial expressions. Your webcam tracks your face. Expression icons scroll up the screen. Hit them at the right moment with the right face.

## Expressions

- **😮 Mouth Open** -- drop your jaw
- **😲 Eyebrows Up** -- raise those brows
- **😙 Tilt Left** -- tilt your head left
- **🤨 Tilt Right** -- tilt your head right

## How it works

Icons scroll up four lanes. When they cross the hit zone, make the matching face. Timing matters:

- **PERFECT** -- dead on, 100 pts + combo multiplier
- **GOOD** -- close enough, 50 pts
- **MISS** -- you weren't making the face, health drops

The BPM starts at 80 and ramps up. By 140 BPM you're cycling through expressions so fast you look like a malfunctioning Chuck E. Cheese animatronic having a spiritual experience.

Miss too many and it's game over. The game captures your mid-expression shame photo.

## Tech

20KB. One HTML file. No build step.

- [TensorFlow.js + BlazeFace](https://github.com/nicolo-ribaudo/face-mesh) for face tracking
- Canvas 2D for rendering
- Web Audio API for chiptune beats and sound effects
- BlazeFace landmark geometry for expression detection (nose-to-mouth distance, eye angle, brow position)

## Run locally

```bash
python3 -m http.server 8000
open http://localhost:8000
```

Camera needs HTTPS or localhost.

## Part of the series

- [Scream Invaders](https://github.com/ashleywolf/scream-invaders) -- Space Invaders, scream to fire
- [Keep It Together](https://github.com/ashleywolf/keep-it-together) -- try not to smile

## License

MIT
