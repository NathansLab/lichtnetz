# Lichtnetz: a neural network made of light, printed foils and op-amps

### ▶ [Open the live demo](https://nathanslab.github.io/lichtnetz/live/)

Draw a digit and watch millions of ray-traced light rays classify it. Needs a WebGPU browser, such as current
Chrome or Edge.

[![Overview](renders/1_uebersicht.png)](https://nathanslab.github.io/lichtnetz/live/)

A hands-on demonstrator for analog optical AI hardware. It recognises handwritten digits without
a processor, memory or ADC between the layers. Light does the matrix multiplications. Overhead-projector
foils hold the weights, and a few op-amps per neuron do the rest.

## The idea

A neural network layer computes `y = W x`. This demonstrator does that with shadows:

1. **Input.** A 32 × 32 green LED panel shows the 28 × 28 image (one pixel stays lit as the bias).
2. **Weights on a foil.** Each LED shines through its own small tile on a laser-printed transparency. The tile
   is a halftone picture of that input's weight row. The LED casts the tile as a shadow onto a 12 × 12
   photodiode array, magnified so one tile covers the whole array. Every photodiode therefore sums
   `brightness × transmission` over all LEDs, which is exactly one row of `W x`.
3. **Neurons in analog electronics.** Photodiodes work in pairs, so a weight can be positive or negative:
   `y = gain · (PD+ − PD−) + offset`. A transimpedance amplifier and an LED driver form a ReLU. The 72 LEDs on
   the back of the board light up the next foil.
4. **Cascade.** There are three identical boards (784 → 71 → 71 → 10). The last board lights one LED per class,
   and the brightest one is the answer.

The geometry follows from `led_pitch · (M − 1) = n_pd · pd_pitch` (M is the magnification). Every board is
the same PCB. All weights *and* biases live on the foils.

**Retraining is a printer job.** Once the hardware is built, you can train it for another task and swap the
three foils (about €6 per set). The same boards then classify letters A–Z instead of digits, or anything else
that fits 28 × 28 pixels.

The concept builds on the lensless LED–mask–photodiode network of
Song et al., *Nature Communications* 2024. That work had a single layer with an LCD mask. Lichtnetz replaces
the LCD with printed foils and stacks layers through analog electronics, with nothing digital in between.

## Simulated performance

Training used a physics-aware model. Each foil was then checked with a Monte-Carlo ray tracer (Lambertian
LEDs, Snell refraction, Fresnel losses, the real 600 dpi halftone bitmap). "Built" means a simulated unit
with component tolerances.

| Task | Ideal | Built unit (0.4 % noise) | 1 % noise |
|---|---|---|---|
| Digits 0–9 (MNIST) | 97.3 % | 95.7 % | 86.8 % |
| Letters A–Z (EMNIST Letters) | 83.6 % | 78.6 % | 64.6 % |

Rough parts cost is about €1,000 including the LED panel and a Raspberry Pi, which only shows the input image.
A larger 16 × 16 board would raise letters to about 85 % for roughly €450 more.

## Renders

All images are path-traced in Blender Cycles from the same scene. The light comes only from the LEDs that
the network turns on for this input (a handwritten "3").

| | |
|---|---|
| ![](renders/3_panel_und_folie1.png) The input digit shines through foil 1 | ![](renders/6_folie1_durchleuchtet.png) Close-up of foil 1: the printed weight tiles, backlit by the panel |
| ![](renders/4_platine1_rueckseite.png) Board 1, back side: hidden-layer LEDs light foil 2 | ![](renders/5_ausgabeplatine.png) Output board: one LED per class |
| ![](renders/7_schatten_auf_photodioden.png) A single lit pixel: its mask tile throws one row of the weight matrix onto the 12 × 12 photodiodes | ![](renders/2_im_nebel.png) The same scene in light haze |

## Contents

- `renders/`: final images (2560 × 1440).
- `blender/lichtnetz.blend`: the complete scene with five cameras. The mask textures are packed in.
  Every lit LED is a point light with its computed brightness. A haze volume is included but hidden.
- `live/`: interactive browser view. Serve the folder (`python3 -m http.server`) and open it in a WebGPU
  browser. It ray-traces a few million rays per input on the GPU and runs the analog electronics model live.
  You can draw your own digits and watch the three weight foils light up tile by tile (click a foil to
  zoom into the 600 dpi halftone). The interface is in German.
- `foils/`: print-ready foils at 600 dpi for digits and letters. Print at 100 % with the toner side facing
  the LEDs.

## Status

The design and simulation are done. Hardware has not been built yet.

## License

© 2026 Nathan Scheufele. You may use, modify and share everything here for any purpose, including
commercial use, as long as you credit **Nathan Scheufele** and link to this repository.

- Renders, Blender scene, foils, text: [CC BY 4.0](LICENSE)
- Code of the live viewer (`live/`): [MIT](LICENSE-CODE)
