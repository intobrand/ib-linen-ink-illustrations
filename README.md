# Linen Ink Illustrations · Skill

[Preview 30 illustrations](https://intobrand.design/illustrations/linen-ink-illustrations) · [Download finished files](https://intobrand.design/linen-ink-illustrations-assets.zip) · [License](LICENSE.txt)

Install the standalone Skill for v1.1.0 with

```sh
npx skills add intobrand/ib-linen-ink-illustrations
```

The [Source ZIP](https://intobrand.design/linen-ink-illustrations-source.zip) includes the finished files and the Skill.

Use this authoring skill to create new editorial SVG illustrations on light backgrounds. The six original examples in `examples/` are style anchors, not six additional products.

1. Open this folder with your design agent and point it to `SKILL.md`.
2. Try: “Create a greenhouse lantern with a miniature orchard inside, using the Linen Ink style.”
3. Inspect the SVG visually, then check its geometry with Python 3.10 or newer (standard library only):

```sh
python3 scripts/illustration_audit.py your-illustration.svg --mode flat-editorial --expected-canvas 240x240 --safe-inset 24 --max-primitives 260 --strict
```

Read `spec.json` for dimensions, palette, and stroke weights. Use `presets/canvas-frame-240px.svg` as a construction guide. Version: 1.1.0.

## Rights

Licensed under the intobrand Free Commercial License (v1.0). You may use and modify the illustrations and companion skill in personal and commercial projects; see `LICENSE.txt` for the restrictions on standalone redistribution. Showcase layouts are for display only.
