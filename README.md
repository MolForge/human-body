<img src="logo.svg" width="72" alt="MolForge" align="right">

# Human body in 3D

**[Open it in your browser →](https://molforge.github.io/human-body/)**

[![The model in the browser](preview.jpg)](https://molforge.github.io/human-body/)

An open 3D model of the human body by [MolForge](https://molforge.ai): skin, skeleton, vessels and organs,
each a separate named part in its place. Turn it, zoom in, take it apart, watch the heart beat and adrenaline
make it race. Take a picture or a video, or stand in front of it in a headset.

If it is useful to you, **[give it a star ★](https://github.com/MolForge/human-body)**: that is how others find it.

## What is in it

- `body.glb`: 24 parts, 510,314 faces, 2.5 MB with Draco compression. Metres, y up, feet on the ground, 1.78 m tall.
- `body.json`: for each part its name, group, colour, one sentence, centre, size and its place in the exploded view; and the ways through the body (heart to brain, adrenal glands to heart…) as lists of points.
- `index.html`: the viewer, one file, no build step. three.js and the Draco decoder are beside it.

| Part | Group | Faces |
|---|---|---|
| Skin | body | 144,332 |
| Skeleton | skeleton | 38,980 |
| Skull | skeleton | 19,010 |
| Brain | organs | 80,686 |
| Lungs | organs | 41,576 |
| Airways | organs | 5,022 |
| Heart | organs | 13,712 |
| Great vessels | vessels | 858 |
| Arteries | vessels | 24,054 |
| Veins | vessels | 17,858 |
| Liver | organs | 14,638 |
| Stomach | organs | 11,362 |
| Intestines | organs | 15,988 |
| Pancreas | organs | 4,778 |
| Spleen | organs | 4,176 |
| Kidneys | organs | 11,872 |
| Adrenal glands | organs | 3,736 |
| Bladder | organs | 4,006 |
| Diaphragm | organs | 40,826 |
| Thyroid | organs | 4,826 |
| Oesophagus | organs | 482 |
| Gallbladder | organs | 5,132 |
| Ureters | organs | 388 |
| Spinal cord | organs | 2,016 |

Each vertex carries `_far`, from 0 to 1: the order in which the part builds itself (vessels and skin out of the heart, an organ from its base).

## Use it

```js
import {GLTFLoader} from "three/addons/loaders/GLTFLoader.js";
import {DRACOLoader} from "three/addons/loaders/DRACOLoader.js";

const loader = new GLTFLoader().setDRACOLoader(new DRACOLoader().setDecoderPath("./draco/"));
const body = (await loader.loadAsync("https://molforge.github.io/human-body/body.glb")).scene;
scene.add(body);
body.getObjectByName("heart").scale.setScalar(1.1);
```

The viewer opens on a part and an action from its address:
`https://molforge.github.io/human-body/#part=heart&apart=0.6&do=beat,flow` (`do`: `beat`, `flow`, `breathe`, `digest`, `labels`, `build`, `alarm`, `tour`).

Keys: `T` tour, `R` reset, `L` labels, `Space` heartbeat, `B` blood, `N` breathing, `D` digestion, `G` build, `A` adrenaline, `P` photo, `V` video.

**On a screen**: drag to turn, wheel or pinch to zoom, right button or two fingers to move.

**In a headset (VR)**: hold one grip to move the body, both grips to turn and resize it; the right stick resizes, the left stick brings it nearer;
a short press of the trigger shows the next thing, a press held one second starts or stops a recording, saved when you leave.

**On a phone (AR, Android Chrome)**: drag to turn, pinch to resize, buttons to take apart, start adrenaline and record.
The recording shows the body as you see it, on a plain background: a web page cannot record the camera picture, use the phone's own screen recorder for that.

To run it on your computer, serve the folder (`python -m http.server`) and open `http://localhost:8000`.

## Licence and credit

- The **model and pictures** are under [CC BY 4.0](LICENSE-MODEL): use them for anything, also commercially, **with a credit and a link**:

  > Human body 3D model by [MolForge](https://molforge.ai), CC BY 4.0, https://molforge.github.io/human-body/

- The **viewer code** is under the [MIT licence](LICENSE).
- three.js and Draco keep their own licences: see [NOTICE](NOTICE).

## What it is not

A diagram for explaining, not a medical reference. It was sculpted from scratch for explainer films, without scan data,
and its proportions and organ positions are checked against 71 ranges for a standing adult, with their sources in [REFERENCES.md](REFERENCES.md). Muscles, nerves and
lymph are not modelled. Corrections are welcome: open an issue.

## MolForge

[MolForge](https://molforge.ai) brings drug-discovery data and tools into one place: 92M+ compounds, approved drugs,
protein targets, patents and papers. [Start free](https://molforge.ai/auth?signup).

Follow: [X](https://x.com/MOLFORGE) · [LinkedIn](https://www.linkedin.com/company/molforge/) · [Instagram](https://www.instagram.com/molforge_ai/) · [YouTube](https://www.youtube.com/@molforge) · [Facebook](https://www.facebook.com/molforge/) · [GitHub](https://github.com/MolForge)
