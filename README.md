# Srikumar Sastry

I am a PhD candidate in Imaging Science at Washington University in St. Louis, advised by [Nathan Jacobs](https://jacobsn.github.io/) in the [Multimodal Vision Research Laboratory](https://mvrl.cse.wustl.edu/). My research focuses on how multimodal learning and generation can help us understand the natural world.

**[Website](https://vishu26.github.io)** · **[Google Scholar](https://scholar.google.com/citations?user=A-nQa6EAAAAJ&hl=en)** · **[CV](https://vishu26.github.io/data/SS_Resume_2026.pdf)** · **[LinkedIn](https://linkedin.com/in/srikumar-sastry)**

## Projects

### [LabPalace](https://github.com/Vishu26/labpalace)

<p><a href="https://github.com/Vishu26/labpalace"><picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 1279px)" srcset="assets/labpalace.webp" width="100%">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/labpalace.webp">
  <source media="(max-width: 1279px)" type="image/avif" srcset="assets/labpalace.avif" width="100%">
  <source type="image/avif" srcset="assets/labpalace.avif">
  <img align="left" width="400" src="assets/labpalace.webp" alt="LabPalace: planets on a timeline, each one a session with Claude, ChatGPT or Gemini. Clicking one opens its experiments and the decision they led to.">
</picture></a></p>

&nbsp;<br>MLOps for your AI agents. Every experiment and decision Claude, ChatGPT and Gemini make, logged on a timeline you can explore and present. It all stays on your computer, in one SQLite file.

```bash
pip install git+https://github.com/Vishu26/labpalace
labpalace demo
```

<br clear="all">

### [rshf](https://github.com/mvrl/rshf)

<p><a href="https://github.com/mvrl/rshf"><picture>
  <source media="(max-width: 1279px)" srcset="assets/rshf.svg" width="100%">
  <img align="left" width="400" src="assets/rshf.svg" alt="An aerial photo of a town square, then the same square as DINOv3-Sat and SatMAE++ embeddings">
</picture></a></p>

&nbsp;<br>30 pretrained models for remote sensing in PyTorch, one call each. Get embeddings from satellite images, coordinates, field photos and sound. [Read the docs](https://rshf.readthedocs.io/en/latest/).

```python
import rshf  # pip install rshf

model = rshf.from_pretrained("satmae",
    "MVRL/satmae-vitlarge-fmow-pretrain-800")
```

<br clear="all">

### [Maploom3D](https://github.com/Vishu26/maploom3d)

<p><a href="https://github.com/Vishu26/maploom3d"><picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 1279px)" srcset="assets/maploom3d.webp" width="100%">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/maploom3d.webp">
  <source media="(max-width: 1279px)" type="image/avif" srcset="assets/maploom3d.avif" width="100%">
  <source type="image/avif" srcset="assets/maploom3d.avif">
  <img align="left" width="400" src="assets/maploom3d.webp" alt="Flying down over a 3D model of Delft's market square, then walking across it toward the town hall">
</picture></a></p>

&nbsp;<br>Build a walkable 3D model of a real place with Claude Code or Codex, from real maps, terrain surveys and street-level photos. This one is the Markt in Delft.

```bash
claude plugin marketplace add Vishu26/maploom3d
claude plugin install maploom3d@maploom3d
```

<br clear="all">

## Publications

<table align="left"><tr><td width="281" height="314" valign="top">
<a href="https://github.com/mvrl/TerraDiT"><img src="assets/terradit.svg" width="100%" alt="Roads, buildings and points drawn on a blank map turn into a satellite image"></a>
<b><a href="https://github.com/mvrl/TerraDiT">TerraDiT</a></b> · ECCV 2026<br>
Unified Spatial Control for Satellite Image Synthesis with Any Geospatial Primitive<br>
<a href="https://arxiv.org/abs/2606.31029">Paper</a> · <a href="https://vishu26.github.io/terradit/">Project page</a>
</td></tr></table>

<table align="left"><tr><td width="281" height="314" valign="top">
<a href="https://github.com/mvrl/proM3E"><img src="assets/prom3e.svg" width="100%" alt="From a photo of a cardinal, a map of where it lives; from a sandpiper, its sound"></a>
<b><a href="https://github.com/mvrl/proM3E">ProM3E</a></b> · CVPR 2026<br>
Probabilistic Masked MultiModal Embedding Model for Ecology<br>
<a href="https://arxiv.org/abs/2511.02946">Paper</a> · <a href="https://vishu26.github.io/prom3e/index.html">Project page</a>
</td></tr></table>

<table align="left"><tr><td width="281" height="314" valign="top">
<a href="https://github.com/mvrl/RCME"><img src="assets/rcme.svg" width="100%" alt="An elephant, a tiger and a cardinal are chordates; the first two are mammals; the tiger is a carnivore"></a>
<b><a href="https://github.com/mvrl/RCME">RCME</a></b> · ICCV 2025<br>
Global and Local Entailment Learning for Natural World Imagery<br>
<a href="https://arxiv.org/abs/2506.21476">Paper</a> · <a href="https://vishu26.github.io/RCME/index.html">Project page</a>
</td></tr></table>

<table align="left"><tr><td width="281" height="314" valign="top">
<a href="https://github.com/mvrl/TaxaBind"><img src="assets/taxabind.svg" width="100%" alt="A photo, a satellite image, a location, a sound, a climate map and a species name pull together into one picture"></a>
<b><a href="https://github.com/mvrl/TaxaBind">TaxaBind</a></b> · WACV 2025, oral<br>
A Unified Embedding Space for Ecological Applications<br>
<a href="https://arxiv.org/abs/2411.00683">Paper</a> · <a href="https://vishu26.github.io/taxabind/index.html">Project page</a>
</td></tr></table>

<table align="left"><tr><td width="281" height="314" valign="top">
<a href="https://github.com/mvrl/GOMAA-Geo"><img src="assets/gomaa-geo.svg" width="100%" alt="An agent uncovers an aerial map square by square until it reaches the church in its goal photo"></a>
<b><a href="https://github.com/mvrl/GOMAA-Geo">GOMAA-Geo</a></b> · NeurIPS 2024<br>
GOal Modality Agnostic Active Geo&#8209;localization<br>
<a href="https://arxiv.org/abs/2406.01917">Paper</a>
</td></tr></table>

<table align="left"><tr><td width="281" height="314" valign="top">
<a href="https://github.com/mvrl/GeoSynth"><img src="assets/geosynth.svg" width="100%" alt="A street map becomes a resort in Hawaii, then an oil refinery with the same layout"></a>
<b><a href="https://github.com/mvrl/GeoSynth">GeoSynth</a></b> · EarthVision 2024<br>
Contextually-Aware High-Resolution Satellite Image Synthesis<br>
<a href="https://arxiv.org/abs/2404.06637">Paper</a> · <a href="https://vishu26.github.io/geosynth/index.html">Project page</a>
</td></tr></table>

<br clear="all">

Also with code: [BirdSAT](https://github.com/mvrl/BirdSAT), Cross-View Contrastive Masked Autoencoders for Bird Species Classification and Mapping (WACV 2024).

<sub>Delft aerial photo: Landelijke Voorziening Beeldmateriaal / PDOK, CC BY. The 3D Delft capture is CC BY-SA 4.0, <a href="https://github.com/Vishu26/maploom3d/blob/main/examples/delft/README.md#credits">with credits here</a>. 24fps > 30fps.</sub>
