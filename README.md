<img src="assets/cover.webp" alt="3D Skills Arsenal. The beak of a clockwork hummingbird slips between the two lines of the title." width="100%">

<p align="center">
  <strong>Direct a 3D shot with Codex.</strong><br>
  <a href="https://github.com/faizer1989/3d-skills-arsenal/raw/refs/heads/main/scene/moon-bloom.blend">Get the .blend</a> · <a href="#start-with-blender-skills">Setup</a> · <a href="TOOLS.md">22 tools</a>
</p>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/bloom.webp">
  <img src="assets/arsenal-loop.gif" alt="Moon Bloom. A basalt moon opens along gold seams above a fjord, reveals a small sun and folds shut again." width="100%">
</picture>

**Moon Bloom** · 34 pieces of basalt, four seconds, one hidden sun. [Watch the MP4](https://github.com/faizer1989/3d-skills-arsenal/raw/refs/heads/main/assets/arsenal-loop.mp4) or [take the scene apart](scene/README.md).

## Start with Blender Skills

Save [`moon-bloom.blend`](https://github.com/faizer1989/3d-skills-arsenal/raw/refs/heads/main/scene/moon-bloom.blend) in a new folder. Open it in Blender 5.2 or 5.3 and press **F12** to render frame 33.

<details>
<summary><strong>Install Blender Skills in Codex</strong></summary>

With Blender, Python 3.9+ and the Codex CLI installed, run these two commands in your terminal to add [Blender Skills](https://github.com/EL4CTEO/blender-skills).

```bash
codex plugin marketplace add EL4CTEO/blender-skills
codex plugin add blender-agent-skills@blender-agent-skills
```

</details>

Start a fresh Codex session in that folder and try this direction.

> Use Blender Skills on a copy of `moon-bloom.blend`. Turn the sun and its glow **ice blue**. Keep the **gold seams**, camera and timing intact. Save as `ice.blend` and render frame 33 to `ice.png`.

[Compare both renders →](scene/README.md#change-the-light)

## Brass grows feathers

<img src="assets/pipeline.webp" alt="Three studies of a hummingbird. A pencil silhouette becomes an articulated brass mechanism, then a living bird in flight." width="100%">

Start with the [shape of the beak](https://github.com/EL4CTEO/blender-skills/tree/main/skills/blender-hardsurface-modeling). Give the [wing a hinge](https://github.com/EL4CTEO/blender-skills/tree/main/skills/blender-character-rigging). Then [time the first wingbeat](https://github.com/EL4CTEO/blender-skills/tree/main/skills/blender-animation) so one last brass feather clicks into place just as the bird lifts off.

[Try the flight brief](SHOTS.md#the-last-feather) · [Watch *Colibri*](https://github.com/remi-kailli/blender-procedural-animation-skill/blob/main/media/colibri_film.mp4)

## A wave in Tokyo

<img src="assets/crossing.webp" alt="White stripes on a wet Tokyo crossing curl into a paper wave behind a red origami crane." width="100%">

The white stripes are the foam. Follow a red paper crane as the road curls behind it.

[Direct the wave](SHOTS.md#paper-tide) · [All three briefs](SHOTS.md)

---

[Tools](TOOLS.md) · [Art & prompts](assets/README.md) · [Credits](NOTICE.md) · [License](LICENSE)
