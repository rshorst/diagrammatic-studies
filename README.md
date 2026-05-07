# Diagrammatic Studies

A browser-based tool for diagrammatic mark-making over photographs.

→ **Live tool: [rshorst.github.io/diagrammatic-studies](https://rshorst.github.io/diagrammatic-studies)**

## What this is

A single-file SVG editor for producing diagrammatic studies — drawings that read as cartographic, geological, or schematic rather than illustrative. Load a photograph, generate a vector trace from its edges, then layer regions, washes, textures, stamps, and annotations on top. Each mark is a vector element; nothing rasterizes; everything stays editable.

The tool was built alongside a research-creation project on self-portraiture and AI, working with face-images that have been recomposed by generative systems. It draws on Nikolaus Gansterer's *Drawing a Hypothesis* and the diagrammatic tradition that treats drawing as a form of thinking rather than depicting.

## Features

- Vector trace from photo (with edge-band selection: strong, all, faint)
- Region detection via colour clustering
- Click-to-fill for regions and photo zones
- Brushes: solid, dashed, dotted, drift, arrow, polyarrow
- Stamps (paintable along a drag): doors, markers, gears, bursts, spirals, nodes, rings, arrows, crosses, plus auto-numbering circles for footnoted annotations
- Region styling: solid fill, semi-transparent wash, twelve textures (forest, halftone, hex, hatch, dot grid, etc.), customisable outlines
- Labels with three styles (italic, upright, caps), three sizes, optional coloured boxes
- Auto-generated legend that exports with the diagram
- Editable title; canvas size presets (landscape, square, portrait, tall, poster)
- Exports to SVG (vector, infinitely scalable) and PNG (1×, 3×, 6×)

## Use

Open `index.html` in any modern browser, or use the live link above. No installation, no build step, no server.

To work on a photo: drag-and-drop into the canvas or use the Load Photo button. The photo sits as a faded background layer; everything you draw goes over it.

## License

MIT. Free to use, fork, modify. See [LICENSE](LICENSE).

## Built with

Vanilla HTML, CSS, and JavaScript. No frameworks, no dependencies. The tool is one file.
