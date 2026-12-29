[3D Skills Arsenal](../README.md) / Moon Bloom

# A sun inside the moon

<img src="../assets/storyboard.webp" width="100%" alt="The moon is sealed at frame 1. Light breaks through at frame 20. At frame 49 the shell is fully open.">

[**Get the .blend**](https://github.com/faizer1989/3d-skills-arsenal/raw/refs/heads/main/scene/moon-bloom.blend) · [MP4](https://github.com/faizer1989/3d-skills-arsenal/raw/refs/heads/main/assets/arsenal-loop.mp4) · [Setup](../README.md#start-with-blender-skills)

Open the file in **Blender 5.2 or 5.3**. The viewport starts in solid shading at frame 33. Press **F12** to see the light, materials and reflections. The scene includes the backdrop and runs without add-ons.

## Change the light

Use the [starter prompt](../README.md#start-with-blender-skills) or make the edit yourself. Keep both renders at frame 33. Watch the sky, then the inner edges of the stone.

<img src="../assets/bloom.webp" alt="Frame 33 with the original amber sun." width="100%">

**Amber** · The warm core and its reflection blend into the gold.

<img src="../assets/ice.webp" alt="Same frame with a pale blue sun, blue light between the fragments and intact gold edges." width="100%">

**Ice** · A blue core separates the light from the metal. Both images are Cycles renders of this scene.

1. Save a copy as `ice.blend`. In the **Inner sun** collection, select **Sun**.
2. In the Shader Editor, find the **Coronal gold** ramp in **Solar fire**. Give the four stops a progression from midnight blue through cobalt and cyan to ice white.
3. Set the point light **Sun spill** to cyan. Keep its animated power and the shell’s **Gold leaf** material.
4. Render frame **33** and save the result as `ice.png`.

## Direct a second take

Play frames **1–96** at **24 fps**. The shell opens in stages, so the first narrow shaft of light has time to register. The pose at 97 returns to the start.

| Frame | What to look for |
| ---: | --- |
| 1 | Gold traces the fault lines in a closed sphere. |
| 20 | The first light escapes between the stones. |
| 31 | The opening widens and the fragments fan out. |
| 49 | The sun is visible between the two sides of the shell. |
| 68 | The pieces begin to cover the light again. |
| 81 | One last flare escapes the narrowing seams. |

Try a second direction in Codex.

```text
Work on a fresh copy of
moon-bloom.blend. Let the
upper fragments open first,
like eyelids. Keep frame 49
fully open and the loop four
seconds long. Show me frames
20, 31 and 49 before
rendering the loop.
```

The image sequence renders to `//frames/bloom-` beside the file at **1440 × 600**. The shell, sun, embers and water are 3D. The mountains are a packed image, so a wide camera orbit will reveal the limits of the backdrop.

[Try a different shot →](../SHOTS.md)
