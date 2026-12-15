# Stretching a loop barely changes its friction loss

A block slides once around the inside of a vertical loop, with friction. Stretch the loop sideways and the track gets longer, but the energy lost hardly changes.

![Animation of a loop changing shape. The track length changes a lot, while the energy lost to friction stays almost the same as for a circle.](loop-animation.gif)

### [▶ Open the interactive page](https://shalomkeshet.github.io/loop-friction/) | [Read the note (PDF)](loop-friction.pdf)

## The result

For one lap of a closed convex loop, with the block in contact throughout,

$$\text{Loss} \approx \left(1 - e^{-4\pi\mu}\right) K_S$$

Here $\mu$ is the friction coefficient, and $K_S$ is the kinetic energy the block would have, without friction, at the height of the loop's **Steiner point**: the average position of the track when every degree of turning counts equally.

## It works for lopsided loops too

![Five loops, each compared with a circle centered at the height of its Steiner point. The energy losses match to within 0.06%.](loop-shapes.png)

Each loop (orange) is compared with a circle centered at the height of its Steiner point (dashed). Blue dots mark the Steiner points, and red squares mark the lowest points, where the block enters. The numbers are the energies lost, in units of $mgB$ ($B$ is half the loop's height), for $\mu = 0.05$ and an entry energy of $12\,mgB$.

The note has the proof, an exact formula, accuracy tests, and references.

## Credits

By Shalom Keshet, December 2026. The derivation was developed with the help of Claude (Anthropic), which also assisted with the numerical checks, literature search and text.
